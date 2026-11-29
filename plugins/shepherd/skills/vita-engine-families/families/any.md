# Any engine (vitaGL, GXM, Vita3K, tooling, audio middleware, process)

Imported 2026-11-28 from the maintainers' notes across 14 ports, game-neutral, lightly edited. Statuses say where a result was seen
(real Vita / Vita3K / Mac / reading files); nothing since 2026-11-25 ran on a real Vita (the test unit was offline). Entries may
overlap; prefer the numbered VH / GT / TR / FA / EX / BN entries in `vita-knowledge` where both exist.

### ANY-001 -- Pillow 13 ignores `bits=8` for palette PNGs
- Status: EXPERIMENTAL (Mac; the installer rule itself is GT-019, device-confirmed). Asset system: any (tooling)
- Finding: Adds to GT-019: `Image.save(..., bits=8)` does not force 8-bit indices in Pillow 13 for a short palette; the file is still written 4-bit. Writing the PNG by hand (IHDR bit depth 8, colour type 3, PLTE, IDAT) is the sure fix; check the VPK as shipped. Vita3K installs and runs such a VPK, so a Vita3K smoke check does not catch it.
- Evidence: Mac: IHDR read back bit depth 4 after `bits=8`; the hand-written PNGs read 8 / 3 and pass `check-sce-png.py`.
- Limits: Pillow 13.0.0 seen.

### ANY-002 -- Each port its own portable Vita3K: parallel smoke checks without sharing a card
- Status: EXPERIMENTAL (Mac / Vita3K). Asset system: any
- Finding: A copy of the (patched) Vita3K app next to a `portable/` folder with its own `config.yml` (pref-path pointing at its own card under `portable/fs`, audio 0, welcome off, presence off), its own firmware copy and its own copy of the owner's shader-compiler module gives each port an instance nobody else touches. The "one run at a time" lock then only has to guard your own instance, and several ports can smoke-test at once.
- Evidence: a maintainers' port (details kept private)
- Limits: ~270 MB per instance on the drive (app + card); patches to the shared build must be re-copied.

### ANY-003 -- Measure skin rigidity on a FOLDED rig, not the raw one
- Status: EXPERIMENTAL (Mac). Asset system: any skinned mesh
- Finding: at LOD0 weights spread smoothly over every neighbouring joint even on hard shells (fingers, tail vertebrae, spine), so per-bone rigidity looks low (24 % of vertices >= 0.95 on one bone) until helper / finger / curve bones are folded into their piece bone (57 %; 73 % at >= 0.8).
- Evidence: Mac measurement on a 99-bone creature folded to 23 piece bones.
- Limits: the fold map is hand-made per rig.

### ANY-004 -- Image-parts characters: bake each piece double-sided
- Status: EXPERIMENTAL (Mac). Asset system: any (offline bake for impostor / Parts rendering; Blender glTF import)
- Finding: a piece cut out of a closed mesh is an open shell. With back-face culling (the glTF importer's default for single-sided materials) views that look into a cut end show see-through holes (one view: 9 % coverage culled vs 28.5 % double-sided). Double-sided fills them with the inner surface at its true depth, which neighbouring pieces hide in the composite.
- Evidence: Mac bake, coverage per view compared.
- Limits: none known.

### ANY-005 -- Image-parts: a curling chain (tail, tentacles) cannot be rigid pieces -- keep it live
- Status: EXPERIMENTAL (Mac). Asset system: any
- Finding: pieces of 5 tail joints each break into visible rods when the tail curls; the seam bands between them are centimetres wide. Keep such chains in the live skinned core (78 % rigid on paper was not enough).
- Evidence: Mac viewer, a tail-strike animation.
- Limits: short chains with small bends may still work.

### ANY-006 -- Image-parts: tight cards cut card fragments 33-48 % for free
- Status: EXPERIMENTAL (Mac). Asset system: any (camera-facing impostor cards)
- Finding: cut each card's quad every frame to the union of its blended views' crop rectangles projected onto the card plane (a 2 x 2 solve per crop corner). Card fragments drop 33-48 %, kept fragments identical. Square cards covering the piece's bounding sphere waste most of their area on long, thin pieces.
- Evidence: Mac fragment counter in the viewer (480 x 544 target), square vs tight, same camera.
- Limits: per-frame CPU for the projection (small).

### ANY-007 -- Image-parts: size view images by texels per metre, not a fixed cell
- Status: EXPERIMENTAL (Mac). Asset system: any
- Finding: a fixed 128 px cell starved a 1.1 m piece (blurry) and wasted pixels on a 0.2 m one; 300 px per metre evened detail out for the same total memory (168 vs 174 MB).
- Evidence: Mac bake, side-by-side.
- Limits: none known.

### ANY-008 -- Image-parts libraries are big on disk: store colour / depth / normals in different formats
- Status: EXPERIMENTAL (Mac). Asset system: any (offline bakes)
- Finding: at 512 px a view is ~270-330 KB as PNG (colour + normal + depth). Lossless WebP colour (~48 KB per cropped view), 16-bit PNG depth (~28 KB) and lossy WebP normals (~14 KB) store it at about a third. WebP lossless method 6 is too slow for 100 K+ frames; method 2 is ~20 ms per crop.
- Evidence: Mac bake outputs.
- Limits: on-device formats (DXT / card cache) are a separate question.

### ANY-009 -- Blender data passes rendered without alpha over a transparent film come out PREMULTIPLIED by coverage
- Status: EXPERIMENTAL (Mac). Asset system: any
- Finding:  An RGB normal, BW depth or BW roughness pass at film_transparent has no alpha of its own, but its edge pixels are already multiplied by the pixel's coverage: measured on the edge band, value / inner value ~= the colour pass's alpha (correlation 0.84-0.9; edge depth 0.16 vs inner 0.48). Blend such passes premultiplied (weight x value, divide by the summed alpha at the end), or edge pixels read as "near" / "dark" and the composite grows a fringe.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### ANY-010 -- Pillow's `Image.resize` on an RGBA image premultiplies internally
- Status: EXPERIMENTAL (Mac). Asset system: any
- Finding:  (resample in premultiplied space, then un-premultiply). Data packed in the A channel (depth, roughness) gets scaled by the colour's coverage: resize data planes as separate L / RGB images.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### ANY-011 -- View-dependent light must not be baked into blended views
- Status: EXPERIMENTAL (Mac). Asset system: any
- Finding:  A specular highlight or rim light sits at a different place on the surface in each baked view; blending the 3 nearest views (~13 deg apart at 256) smears it into a matte patch and a pale silhouette halo. Bake albedo + normal + roughness and light per pixel (the "Relit cards" section).
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### ANY-012 -- Pick the nearest baked views through a direction lookup table, not a scan
- Status: EXPERIMENTAL (Mac). Asset system: any
- Finding:  A cube map over directions with R = ceil(sqrt(views)) cells per face side, each cell holding the 12 views nearest its centre, gives exactly the scan's nearest-4 (0 differences in 110,000 random directions at 16-256 views) for 12 dot products per card; built in ~2.5 ms per piece at 256 views (the build grows as views^2: precompute it offline for 2,048).
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### ANY-013 -- ObjectWorldPositionAndRadius.w is the bounds SPHERE radius
- Status: EXPERIMENTAL (Mac). Asset system: any
- Finding:  (farthest vertex from the box centre x max axis scale, capped at the world box extent's length), not the box half-diagonal (sqrt(3) too big for a sphere). Materials use it: a planet pack's atmosphere ray-tests the planet as 0.9 x its own radius.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### ANY-014 -- Find what kills an input in a big shader by knockout + trace diff
- Status: EXPERIMENTAL (Mac). Asset system: any
- Finding:  knock out each texture on a thin strip (seconds per run) to see which ones matter, then record every instruction's result on a few pixels in two runs (input on / off) and find the instruction after which the runs agree again.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### ANY-015 -- Sky specular is the cubemap GGX-prefiltered at the surface's roughness, not irradiance
- Status: EXPERIMENTAL (Mac). Asset system: any
- Finding:  the cosine-blurred stand-in made a rough-metal planet's reflection ~1.8x too bright where it reflects the dark lower hemisphere.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### ANY-016 -- A level's lighting can live in other streamed levels
- Status: EXPERIMENTAL (Mac). Asset system: any
- Finding:  the game's title level streams inside the host map's persistent map; the host map's always-loaded sky light and unbound post-process component light and grade the title. Search all maps for the ones that stream a level, and read their always-loaded sub-levels' lights, sky lights, fog and unbound volumes.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### ANY-017 -- Only bOverride-flagged post-process fields apply
- Status: EXPERIMENTAL (Mac). Asset system: any
- Finding:  ; a volume can store many values that do nothing. And a sequence can key a volume's BlendWeight (0 in the level here, 1 while the title plays): read the sequence's ObjectBindings (their Tracks are 1-based export indices) and the float / color sections' default values.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### ANY-018 -- A teal grade from ColorContrast.r > 1
- Status: EXPERIMENTAL (Mac). Asset system: any
- Finding:  : per-channel contrast around 0.18 pulls red down in the darks of a dark scene while whites stay white. Check the colour-correction vectors of every volume in effect before blaming lights.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### ANY-019 -- Pillow decodes BC6H clamped to 8 bits
- Status: EXPERIMENTAL (Mac). Asset system: any
- Finding:  HDR cubemaps (sky lights) need a float BC6H decoder; validate one against Pillow on every texel below 1.0 (`a converter script`: 0 of 205,134 differ, 13 of 14 modes exercised).
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### ANY-020 -- Title / menu scenes often light per object with lighting channels and fake the sun in materials
- Status: EXPERIMENTAL (Mac). Asset system: any
- Finding:  Check `LightingChannels` on every mesh and light (here the ship takes channel 1 only, the station 0, the "sun" 2 with no mesh) and `bAffectsWorld` / `bVisible` on the directional light, and read the planet's sun direction from its material instance's "Light Vector" (and note its sign convention per material: the atmosphere's instance stores it negated).
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### ANY-021 -- A cooked TextureCube is the 2D platform data with six faces per mip
- Status: EXPERIMENTAL (Mac). Asset system: any
- Finding:  (+X, -X, +Y, -Y, +Z, -Z concatenated); Pillow decodes BC6H (DDS DX10, DXGI 95 = BC6H_UF16) but clamps to 8 bits (fine for dark nebulae, not for HDR lighting).
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### ANY-022 -- Cascade particle timing survives cooking as plain data
- Status: EXPERIMENTAL (Mac). Asset system: any
- Finding:  EmitterDuration (the loop), the burst list, Lifetime, StartColor / StartSize, and AlphaScaleOverLife as a lookup table (values sampled evenly over life, with TimeScale / TimeBias). That is enough to rebuild blinking lights as sprites with the game's timing.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### ANY-023 -- The Vita's 960 x 544 is 30:17, not 16:9
- Status: EXPERIMENTAL (Mac). Asset system: any
- Finding:  keep the game's horizontal FOV and extend the height (2 px at 960 wide), or crop 2 px; don't stretch.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### ANY-024 -- Layer tint defaults in a layered master (pure 0.2 primaries here) are placeholders
- Status: EXPERIMENTAL (Mac). Asset system: any
- Finding:  : the compiled shader of a stack either drops the tint or reads the instance's override. Check by forcing the tint and re-running.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### ANY-025 -- A movable SkyLight with CastShadows 0 lights every interior surface unblocked
- Status: EXPERIMENTAL (Mac). Asset system: any
- Finding:  (no static lighting means no sky occlusion); only screen-space AO darkens it in the game. A per-vertex AO from a few short rays stands in at pack time.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### ANY-026 -- Measure whether per-vertex light can work before relying on it
- Status: EXPERIMENTAL (Mac). Asset system: any
- Finding:  (`a converter script`): in the game's hub half the interior surface is in triangles with a longest edge >= 4.6 m even at LOD0, so light pools, spot cones and shadow edges on walls and floors can't show per vertex (4.6 m at LOD0); dense props bake well. Interiors of big modular panels need lightmaps.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### ANY-027 -- Material emissive decides glow, not the master's name
- Status: EXPERIMENTAL (Mac). Asset system: any
- Finding:  a material whose compiled shader writes a strong emissive over most of its surface is a light fixture; drawn lit by its base colour alone it reads as a dull grey panel.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### ANY-028 -- A wine/CrossOver game window is NOT capturable by background desktop automation (bench gotcha)
- Status: EXPERIMENTAL (Mac). Asset system: any (Mac observation habit)
- Finding: a Windows game run under CrossOver/wine exposes no accessibility window to macOS background window-capture tools -- even windowed -- because it renders in a layer the window API does not enumerate; background screenshot finds no window. Reading the real game on a Mac therefore needs the user to screenshot, or full-screen control; synthetic input into a wine game is historically unreliable. Separately, a fullscreen game hides the OS permission dialog behind itself (the user must switch away from the game to approve it).
- Evidence: Mac; background capture returned "no window" for the CrossOver helper process both fullscreen and windowed.
- Limits: a true dev build or a non-wine port would expose a normal window.

### ANY-029 -- Building Windows/Linux-oriented C++ game tools on macOS arm64 (gotcha + fix)
- Status: EXPERIMENTAL (Mac). Asset system: any (host tooling)
- Finding: UE asset tools (UsmapGen, and CUE4Parse's natives) assume x86 + LLD + GNU link flags and won't build on Apple Silicon as-is. Working recipe: build the tool as **x86_64 and run under Rosetta** (`-DCMAKE_OSX_ARCHITECTURES=x86_64`) so `-march=x86-64-v3` is valid; turn OFF proprietary bits you don't need (`-DUSMAPGEN_OODLE=OFF`); and patch the compiler-options CMake so macOS does NOT force `CMAKE_LINKER_TYPE LLD`, uses `-dead_strip` instead of `--gc-sections/--icf=all`, and skips the Linux `--rtlib/--unwindlib/ -static` flags (`-static` fails on macOS: `ld: library 'crt0.o' not found`). A disassembler-based tool disassembles the x86 game exe regardless of the tool's own arch, so an x86_64/Rosetta build is fine. Apple clang 21 has the C++23 (`<print>`/`<expected>`) these need.
- Evidence: Mac; each flag failed the build in turn until guarded to non-Apple.
- Limits: patches are local to the vendored clone, not upstreamed; Rosetta must be installed.

### ANY-030 -- Event-graph timers: sum delays along the path, but drop delay -> reset self-loops
- Status: VERIFIED (reading files). Asset system: any visual-scripting / event-graph data
- Finding: To read a fuse or trigger time from an event graph, sum the delay nodes along the path from the trigger event to the effect. Skip loops where a delay feeds a Reset or itself: those are repeat timers, and following them multiplies the times. Paths through `CompareBool` on a replicated state turned out to be *cancels* (disrupt / defuse), not alternative fuses.
- Evidence: reading files; the fuse values matched the expected behaviour after the loop rule was added.
- Limits: still needs a capture from the running game to confirm the real-time behaviour.

### ANY-031 -- Tell a normal map's green convention (OpenGL vs DirectX) without a reference
- Status: EXPERIMENTAL (Mac). Asset system: any
- Finding: A real height field's mixed derivatives must agree, so the stored X / Y channels' cross-slopes (d(X)/d(row) against d(Y)/d(column)) correlate with a fixed sign. In image row order (y down), a *negative* correlation means OpenGL-style green (Y up), and a positive one DirectX-style. No flip is needed for Blender / GL when it comes out negative.
- Evidence: Mac. Correlations of -0.48 to -0.63 over 58k-717k samples per map. In Blender the bevels then light consistently.
- Limits: needs enough detail in the map (flat maps give no signal). Mirrored UV islands blur the result.

### ANY-032 -- No ATRAC9 encoder exists outside Sony's SDK
- Status: OBSERVED (search). Asset system: any
- Finding: We found no legitimate ATRAC9 encoder outside Sony's own SDK tool. A port that wants hardware audio decoding has no clean route, so plan software-decoded formats (ADPCM etc.) or the Vita's MP3 / AAC hardware decoders instead.
- Evidence: tool search, 2026-10-31.
- Limits: a legitimate encoder could appear later.

### ANY-033 -- "Parts": split a hard-surface character into rigid pre-rendered pieces over a live skinned core
- Status: EXPERIMENTAL (Mac); the bake and viewer steps are still in progress. Asset system: any (3D characters)
- Finding:  - The method: take each rigid piece (helmet, plates, boots) out of a skinned character, to be drawn as images pre-rendered from many angles and placed by the skeleton. The bending parts (undersuit, gloves, joints) stay a live skinned mesh underneath. - Split rule that worked: armour = the material's armour-mask channel OR a white colour test. Join armour into connected plates, welding vertices by position. Give each whole plate to the bone with the most summed weight, so no plate is cut and left / right match. - Fold the ~250-bone rig to ~22 piece bones. - Result: ~16 pieces, and the live core keeps ~30% of the triangles. At a ~4k-triangle LOD that is ~1.3k skinned triangles plus 16 cards.
- Evidence: Mac (Blender check renders of the split, at two LODs).
- Limits: only for hard-surface costumes. Faces, hair, cloth and capes stay live or use flipbooks. The GPU saving is small (it is about looks, not speed).

### ANY-034 -- Parts on the Vita: a predictive view cache in video memory, not RAM
- Status: THEORETICAL. Asset system: any
- Finding:  - Reading one view at a time from the card is too slow: an arm crosses ~20 views a second, and each random card read costs ~3 ms. - But baked poses make the motion predictable, so the engine can prefetch tiles of neighbouring views (~48 KB a read) 0.5-1 s ahead into a fixed video-memory cache. The full library stays on the card, and a quarter-size set stays resident as the fallback on a miss. - Estimate: a 16-32 MB cache for ~10 visible soldiers instead of 120-320 MB resident.
- Evidence: reasoned from device card-read figures measured by another port.
- Limits: video memory is shared with map textures and framebuffers; the cache size comes out of that budget.

### ANY-035 -- First person as Parts along the animation paths, not per-clip image sequences
- Status: THEORETICAL. Asset system: any
- Finding: Pre-render the first-person gun pieces (body, barrel, scope, trigger ...) only from the views the real first-person animations visit, plus a margin for sway and recoil. Then let the animations place them, with per-pixel depth for small offsets. Size no longer grows with the clip count. Estimate for a full shooter: ~3-4 GB for every gun, attachment and animation, versus ~60-100 GB for layered clips. Hands stay live 3D.
- Evidence: reasoned from mesh counts read from the files.
- Limits: needs the animation reader. A non-default field of view needs its own capture.

### ANY-036 -- Rigid vehicles and thrown objects as pre-rendered images, with effects live
- Status: THEORETICAL. Asset system: any
- Finding: Ships in space fights, and thrown or small rigid objects, are drawn as images picked by their angle to the camera (octahedral or view-sphere impostors rendered offline at full quality). Lasers, missiles and explosions stay live. Image sizes follow the 960x544 screen and the Vita's compressed formats (PVRTC / UBC), not the PC's assets.
- Evidence: reasoned.
- Limits: things that deform or are seen up close need live geometry.

### ANY-037 -- Baked PVS + portals for 3D maps (conservative, checked to 0 differing pixels)
- Status: THEORETICAL. Asset system: any 3D
- Finding: Bake visibility on the host. - Cells: a 4-8 m grid outdoors, one cell per room indoors. From sample points, render the static blockers with per-cell ID colours. Bake conservatively: shrink the blockers and add neighbour cells. - Store one RLE bit row per cell. At runtime, look up the *camera's* cell and frustum-test only the objects in visible cells. Portals for doorways. - The same data gives AI sight culling, network update tiers and streaming hints. - Check: 0 differing pixels with PVS on versus off over thousands of cameras. - Estimate: ~0.5 MB raw for 2,000 cells, 5-20x smaller compressed.
- Evidence: reasoned. Each object walk costs a RAM miss (~250 ns, device-measured by another port), which is why culling before the walk pays.
- Limits: little gain on open maps or from high cameras; only static, non-destructible geometry may block.

### ANY-038 -- Changing lights without live GI: light layers in the lightmap
- Status: THEORETICAL. Asset system: any
- Finding: Bake each light that can change (a flickering torch, a lamp, an alarm) into its own lightmap channel. The shader adds the channels times each light's current colour and brightness: flicker and switching for a few multiply-adds per pixel. For bigger changes, blend 2-4 baked snapshots. Precomputed light transport (the Enlighten kind) only at low resolution on a spare core.
- Evidence: reasoned.
- Limits: a few channels per texel. Moving lights stay direct and live.

### ANY-039 -- 3D drawing tricks for the SGX that a 2D port never needs
- Status: THEORETICAL. Asset system: any 3D
- Finding:  - Drop mip levels no camera ever samples on a 960x544 screen: sample cameras over the map at bake time. - Use geomorphing between LODs instead of dithered fades. Fades use discard, which switches off the GPU's free hidden-surface removal. - Reorder indices at bake time for the vertex cache and tile binning, and keep LOD triangles above ~10-20 px. - Draw the first-person weapon last, in its own depth range.
- Evidence: reasoned. The discard / hidden-surface-removal fact comes from another port's device work.
- Limits: none measured yet.

### ANY-040 -- Size a whole port in minutes with a read-only metadata pass
- Status: EXPERIMENTAL (Mac). Asset system: any
- Finding: Before planning kits, index the owner's install read-only. Names, sizes, LOD triangle counts, bone counts, texture sizes, map lists and first-person mesh counts are all metadata, with no assets copied. It took seconds of run time, and it replaced guessed budgets (e.g. "we must build LODs") with real ones ("the shipped fourth LOD fits").
- Evidence: Mac. The whole install indexed in ~3 s with ~350 MB RAM. All derived lists stay outside the repo.
- Limits: needs a reader for the engine's containers first.

### ANY-041 -- Compressonator CLI on a Mac: the vendor launcher breaks on paths with spaces
- Status: VERIFIED (Mac). Asset system: any
- Finding: AMD Compressonator CLI's Mac build is x86_64 (it runs under Rosetta). Its own launcher script breaks when the install path contains a space. A tiny wrapper that sets `DYLD_LIBRARY_PATH` and `DYLD_FRAMEWORK_PATH` and runs the binary directly fixes it.
- Evidence: Mac, CLI 3.1.
- Limits: Mac only.

### ANY-042 -- PVRTexTool has no Mac build
- Status: OBSERVED. Asset system: any
- Finding: Imagination's PVRTexTool (for PVRTC / PVRTC-II) ships no macOS build. Its Linux installer runs in a Linux VM (e.g. OrbStack), and the owner must accept Imagination's licence there. Plan for that before a texture kit needs PVRTC.
- Evidence: Mac, 2026-10-31 (installer downloaded, not installed).
- Limits: none known.

### ANY-043 -- Check renders: use a fixed palette for segment / piece colours
- Status: EXPERIMENTAL (Mac). Asset system: any
- Finding: A golden-ratio hue palette in a piece-split check render made one shoulder look split unevenly, which the bone weights didn't show. A fixed, hand-picked palette removed the false alarm.
- Evidence: Mac (Blender check sheet).
- Limits: none known.

### ANY-044 -- A Mac test bench to judge a render idea by eye before any engine exists
- Status: EXPERIMENTAL (Mac). Asset system: any
- Finding:  - The pipeline: headless Blender (`--background --python`) for every check (clay, posed and textured sheets; Eevee ~0.2 s a frame at 400x640), then a WebGL viewer served locally, with a live-3D / pre-rendered / side-by-side switch. - This lets the owner judge an image-based trick (look, seams, popping) before any Vita code is written.
- Evidence: Mac. Steps 1-4 done, bake and viewer in progress.
- Limits: says nothing about Vita speed or memory.

### ANY-045 -- BC6H through Pillow / texture2ddecoder is clamped to 8 bits; sample it on the GPU instead
- Status: VERIFIED. Asset system: any (Mac tooling)
- Finding: common Python decoders clamp BC6H (HDR) to 8 bits. WebGL2 in the Mac browser pane exposes BPTC, so a viewer can upload the raw BC6H blocks and sample true HDR on the GPU.
- Evidence: Mac; the extension is present and the raw blocks render.
- Limits: Mac viewer only; the Vita has no BC6H (its HDR path is a different format choice at pack time).

### ANY-046 -- A desktop WebGL2 viewer holds a whole AAA level at LOD0
- Status: EXPERIMENTAL. Asset system: any (Mac reference viewer)
- Finding: a whole level of a recent AAA shooter (several million triangles at LOD0, every placement drawn) runs in a plain WebGL2 viewer on an M4 Pro at ~3 ms GPU per frame when instanced by mesh + LOD + material. A Mac reference viewer needs no decimation and can use the game's own LOD distances (then ~0.7-1.9 ms).
- Evidence: Mac, GPU timer queries.
- Limits: Mac only; says nothing about the Vita.

### ANY-047 -- Free-hanging cloth stays live, as a two-sided cut-out in the live core
- Status: EXPERIMENTAL. Asset system: any (Parts characters)
- Finding: a long free-hanging cloth (a cape) can't be rigid image pieces; it goes into the live skinned core as a two-sided cut-out. Same lesson as another port's "curling chains (tails, tentacles) stay live".
- Evidence: Mac viewer, by eye in three views.
- Limits: Mac only; the cost on the Vita is unmeasured.

### ANY-048 -- A `//` comment inside a one-line shader statement silently breaks a WebGL viewer
- Status: FAILED. Asset system: any (WebGL2 tooling)
- Finding: shader source joined onto one line with a `//` comment in it swallowed every declaration after the comment. The page loaded and drew nothing; only the browser console showed the compile error. Use block comments or keep newlines.
- Evidence: Mac browser pane.
- Limits: only where shader text is built as one line.

### ANY-049 -- A memory check before each job step misses dips in the middle of a step
- Status: OBSERVED. Asset system: any (Mac bench)
- Finding: a free-memory check that runs only before each bake piece misses short drops caused by other programs mid-piece; check periodically during long steps too if the rule is meant to catch those.
- Evidence: Mac, observed while other jobs ran.
- Limits: -

### ANY-050 -- Parts sharpness sits between the low and high LOD; the biggest piece is the softest
- Status: EXPERIMENTAL. Asset system: any (Parts characters)
- Finding: by eye, Parts keep the high-LOD outline and shapes (clearly better than the low LOD) but are softer than the high LOD up close. A fixed image size per piece gives the largest piece the fewest pixels per cm; size each piece's images to its real size.
- Evidence: Mac viewer, a three-way comparison sheet (low live / Parts / high live).
- Limits: by eye on the Mac; not a Vita result.

### ANY-051 -- Vita3K: sceKernelExitProcess returns; an app's own exit falls through
- Status: EXPERIMENTAL (Vita3K only; on the device the call ends the process). Asset system: any
- Finding: In Vita3K, sceKernelExitProcess returns to the caller (the app is closed a moment later). newlib's exit() then runs on into whatever code follows it, so an app that "exits" from a message screen goes on running. After the call, sleep forever; Vita3K then closes the app cleanly ("Game closed", back to its home screen). The same fall-through gives a SIGTRAP (exit 133) at every normal app exit in Vita3K.
- Evidence: Vita3K 0.2.1 (Mac): with exit(0) the app ran on behind its message; with sceKernelExitProcess + sleep the run log ends at the closing line and Vita3K logs "Game closed".
- Limits: emulator behaviour; harmless on hardware either way.

### ANY-052 -- Vita3K reports no firmware and a meaningless "measured" CPU clock
- Status: EXPERIMENTAL. Asset system: any
- Finding: sceKernelGetSystemSwVersion is unimplemented in Vita3K (empty string, version 0), and a clock measured by timing a loop of dependent adds against process time gives nonsense (process time is not the emulated CPU's). Log both, but only trust the device's numbers.
- Evidence: Vita3K: firmware "(not given) (0x00000000)", "measured" 106,667-120,755 MHz for a 444 MHz setting.
- Limits: Vita3K only.

### ANY-053 -- Vita3K refuses the 4th core; probe it and fall back
- Status: EXPERIMENTAL here (VERIFIED on a real Vita in another port, per its notes). Asset system: any
- Finding: Asking for CPU3 (affinity mask 0x80000) without a core-unlock plugin fails with 0x80028025 (SCE_KERNEL_ERROR_ILLEGAL_CPU_AFFINITY_MASK); read the mask back (0x70000 = cores 0-2) and carry on with 3 cores.
- Evidence: a maintainers' port (details kept private)
- Limits: with a core-unlock plugin on the device the probe should succeed.

### ANY-054 -- Free memory at boot, for the black-box log
- Status: EXPERIMENTAL (Vita3K's numbers are not the device's). Asset system: any
- Finding: sceKernelGetFreeMemorySize plus a binary-searched malloc gives a one-line memory picture at boot (main, CDRAM, physically contiguous, the heap's largest block). Vita3K with ATTRIBUTE2=12: main 177 MB free, CDRAM 112 MB, contiguous 26 MB, largest heap block 262,080 KB.
- Evidence: Vita3K run logs.
- Limits: the largest-block search allocates and frees; do it before the app's own big allocations.

### ANY-055 -- The extended memory budget needs ATTRIBUTE2=12 in param.sfo, and nothing sets it by default
- Status: EXPERIMENTAL here. Asset system: any
- Finding: `vita-mksfoex -d ATTRIBUTE2=12` gives an app ~365 MiB of main memory instead of 256; without it a large heap plus vitaGL's pool is tight. Check it in the packed param.sfo at every build.
- Evidence: a maintainers' port (details kept private)
- Limits: none known.

### ANY-056 -- The runtime shader compiler: check for it before vitaGL starts, and say so without the GPU
- Status: EXPERIMENTAL (Vita3K). Asset system: any vitaGL app
- Finding: vitaShaRK loads only `ur0:data/libshacccg.suprx`. stat() it before vglInit; if it is missing, draw a plain text message into a memblock framebuffer (CDRAM, A8B8G8R8, sceDisplaySetFrameBuf, a 5x7 bitmap font) that says to extract it from the user's own Vita (never shipped, never downloaded), wait for a button, exit. Without the check vitaGL just fails later.
- Evidence: Vita3K, both with a test switch that pretends it is missing and with it genuinely missing (a card without it): the message shows, the app closes.
- Limits: the message's wording is the port's; the font covers capitals, digits and a little punctuation.

### ANY-057 -- vitaGL with Vita3K: three things that stop a first run
- Status: EXPERIMENTAL. Asset system: any vitaGL app
- Finding: (1) vitaGL's boot splash runs on a thread with a second GPU context; Vita3K allows one (ALREADY_INITIALIZED, then a fault) -- link with `--wrap=invoke_splashscreen` and a do-nothing wrapper if the app has its own intro. (2) The immediate-mode vertex pool is vglInitExtended's first argument and is unchecked: 0 sends the first vertex to address 0; size it from a counted peak (vitaGL writes 96 bytes a vertex). (3) vitaGL's scissor draws into the GPU's mask with a full-screen pass at every enable / disable; avoid toggling it per draw.
- Evidence: Vita3K; the vertex count measured on the Mac (peak ~16,300 a frame -> a 4 MB pool).
- Limits: the splash wrap only when the app shows its own start-up screen.

### ANY-058 -- vitaGL's fixed-function lighting sums alpha too: faded lit models draw solid
- Status: EXPERIMENTAL (Vita3K). Asset system: any vitaGL app using fixed-function lighting
- Finding: vitaGL's generated fixed-function shaders sum a lit vertex's alpha like its colour (emission + ambient terms + each light's terms), where desktop GL takes the material diffuse alpha alone. Passing those terms with alpha 1 makes every lit draw opaque. Set the emission's and the lights' alphas to 0 and the global ambient's to 1: the sum is then the vertex alpha; desktop GL ignores those alphas, so one code path serves both.
- Evidence: reading vitaGL's shader text inside the library; Vita3K fade-ins then match the Mac within a few brightness levels.
- Limits: vitaGL version of late 2026; re-check after an update.

### ANY-059 -- vitaGL: two texture units in fixed function; a third layer needs a shader, written in GLSL
- Status: EXPERIMENTAL. Asset system: any vitaGL app
- Finding: vitaGL's fixed function has 2 texture units. Three-layer materials need a small shader that repeats vitaGL's own lighting, the combiner steps, the alpha test and fog. This vitaGL translates every shader it is given from GLSL to CG; CG source handed to it fails ("varying already claimed", uniforms at -1). Write such shaders in GLSL, and route vitaShaRK's log hook into the app's log so compile errors are visible.
- Evidence: Vita3K: with the third layer passed through, the shader's frame equals vitaGL's two-layer frame pixel for pixel.
- Limits: vitaGL version of late 2026.

### ANY-060 -- vitaGL has no texgen: sphere-map on the CPU
- Status: EXPERIMENTAL. Asset system: any vitaGL app porting desktop fixed-function GL
- Finding: GL_SPHERE_MAP texture generation is missing in vitaGL; compute the sphere-map coordinates per vertex on the CPU (shared code for both hosts keeps the Mac a reference).
- Evidence: Vita3K + Mac frames.
- Limits: CPU cost per environment-mapped vertex.

### ANY-061 -- Immediate mode to vertex arrays: same frames, far fewer calls
- Status: EXPERIMENTAL (Mac; the device's speed-up is unmeasured). Asset system: any port drawing through vitaGL
- Finding: Keep the drawing code's begin / vertex calls but collect them into packed arrays and draw each with one glDrawArrays (an attribute that never changes inside a draw passes once as the current value). Split quads 0-1-3 / 1-2-3 like desktop GL, or thin features (beams, surf lines) get single-pixel steps.
- Evidence: Mac: reference frames differ in 13 pixels, each by 1 (the other diagonal: 1,747 pixels on one frame); ~5 library calls a vertex removed.
- Limits: none known.

### ANY-062 -- One determinism check for everything: the engine-call log
- Status: EXPERIMENTAL (as a method: VERIFIED by reproducible checks on the Mac). Asset system: any port with its own engine layer
- Finding: Log every call the game makes into the engine (with arguments and answers) and compare byte for byte: across builds (a speed change must not change it), hosts (Mac, the Vita build under QEMU, Vita3K) and drawn vs headless. A difference means the change touched the game, not just its look. Rule found the hard way: drawing must never decide what the game sees (a renderer that set a game option from the window's shape made two hosts play different games).
- Evidence: Mac / vlx / Vita3K: identical logs over 1,800-4,000 frames (8.8 M lines wide); the one divergence found was traced to the renderer setting a game option.
- Limits: log size (hundreds of MB on device runs: keep it off there).

### ANY-063 -- A sound-off switch changes the game's code path
- Status: EXPERIMENTAL. Asset system: any
- Finding: Hiding the sound device from a game (a "no sound" switch) is not just silence: the game takes another path (no sound threads), so frame-for-frame comparisons with a run that has sound drift apart. Compare runs with the same sound setting; mute the host instead.
- Evidence: Vita3K vs Mac, the same scripted input: frame 1950 at different scroll positions and scores with sound off in one.
- Limits: games that never look for a sound device.

### ANY-064 -- Run folders: one-shot test setups beside the play data
- Status: EXPERIMENTAL (Mac / Vita3K). Asset system: any
- Finding: Instead of a full data copy per benchmark, a folder (`bench-*`) with only what differs (an env file, an input script, a save file) placed inside the data folder is used for one start: a done-marker is written at once, its env replaces the root's, reads look in it first, every write goes into it. The play setup beside it is never changed.
- Evidence: the device package went from 54 MB to 20 MB (each benchmark 56 KB); Mac and Vita3K: the run used the folder, the root's files untouched.
- Limits: the app's own file layer must route reads and writes through one function.

### ANY-065 -- Set the clocks; nothing else does
- Status: EXPERIMENTAL here. Asset system: any
- Finding: An app runs at the launch clock unless it sets its own; set 444 / 222 / 222 / 166 MHz (CPU / bus / GPU / crossbar) at start and log what the kernel reports.
- Evidence: a maintainers' port (details kept private)
- Limits: a per-title overclock plugin profile overrides it.

### ANY-066 -- newlib on the Vita prints %zu literally
- Status: EXPERIMENTAL. Asset system: any vitasdk app
- Finding: The Vita's printf printed "zu" for %zu; cast to unsigned and use %u.
- Evidence: Vita3K run log.
- Limits: the vitasdk newlib of late 2026.

### ANY-067 -- Widescreen (Hor+) for a fixed 4:3 camera game, drawing only
- Status: EXPERIMENTAL. Asset system: any game drawing its HUD as planes in front of the camera
- Finding: Widen the full-screen camera's view at the same focal length; keep every game-logic visibility question answered with the 4:3 view. Move HUD elements as whole groups (the scene node each hangs under): wholly in the left third -> to the left edge, wholly in the right third -> right edge, anything reaching the middle stays (centred messages, fades). Survey the side strips for pop-ins before fixing: most are bombs, wreckage and kills (natural); a real spawn pop is a model that appears with no other model near it in 3D the frame before (on screen a passing aircraft can look as close as a bomb to its launcher); fade those in over ~0.2 s.
- Evidence: Mac: five whole levels surveyed by log (every group and every appearance in the strips); the game's log identical drawn and headless; Vita3K shows the HUD at the wide edges.
- Limits: games whose HUD is not grouped per element need another key (draw order, texture).

### ANY-068 -- Measuring a 2D/HUD look at the Vita's size: compare to the ideal, not to "pixel for pixel"
- Status: EXPERIMENTAL. Asset system: any
- Finding: A desktop game's 2D is often drawn through the texture filter at fractional scales already; the honest target on the Vita is the desktop frame shrunk to 544 lines with a Lanczos-3 filter. Drawing straight from the art at the final size came within ~1 / 255 (PSNR ~39 dB, sharpness 0.95-1.0); a texture LOD bias to mimic the desktop mip choice sharpened 3D past the ideal.
- Evidence: Mac at the Vita's resolution vs the ideal.
- Limits: the device's own sharpness check stays.

### ANY-069 -- Overdraw meter with occlusion queries
- Status: EXPERIMENTAL. Asset system: any port with a desktop GL reference renderer
- Finding: Wrap each draw in a GL_SAMPLES_PASSED query to count the pixels it fills, classify draws as see-through / blended but solid / opaque, and log screens' worth per frame; run whole levels to find the heaviest scene for the device benchmark. Seen on the way: a scene can blend nearly everything with textures that have no see-through texels (drawing those unblended is pixel-identical: a speed backup).
- Evidence: Mac, five levels at the Vita's resolution.
- Limits: desktop GL only (the Vita build has no such queries in this port).

### ANY-070 -- Emulator test runs: pin the card path in a private config copy
- Status: OBSERVED. Asset system: any
- Finding: Vita3K re-saves its config; a long-open Vita3K window can write back an older storage path (pref-path) while scripted tests run, so a test that copies the user's config silently runs on another card (no data, no shader compiler). Generate the private run config with the card path set explicitly (and `-c private.yml -w` so the user's config is never written).
- Evidence: Vita3K on the Mac, 2026-11-27: the user's config.yml flipped back to an old pref-path at 17:33; the next test ran on the internal disk.
- Limits: Vita3K's Qt build of late 2026.

### ANY-071 -- Window captures of Vita3K: hold the frame
- Status: EXPERIMENTAL. Asset system: any
- Finding: Vita3K hands glReadPixels a black frame and its window can lag a few frames while it builds GPU pipelines. To capture an exact frame, the app re-shows that frame for ~3 s with its clock held (a "hold" list in its env), writes a marker file when it has shown it 0.5 s, and the script captures the window then. Vita3K's background pipeline building also skips draws until ready (black first frames of a level); turn async pipeline compilation off in the private config for frame checks.
- Evidence: Vita3K captures matched to Mac frames.
- Limits: the app must be able to redraw a frame without advancing.

### ANY-072 -- A speaker queue that holds its level
- Status: EXPERIMENTAL. Asset system: any port mixing sound per game frame
- Finding: A mix made once per game frame and played on the audio hardware's own clock needs a queue that keeps a target level (~46 ms on the Vita) by steering the playback rate a little (a quick term of at most 0.5 % from the level, a drift term at most 0.2 % for the two clocks, a larger term when the game's own pacing shows it is behind). A plain ring breaks every ~30 s from a 100 ppm clock difference alone.
- Evidence: Mac (SDL callback) and Vita3K (BGM port thread), shared code.
- Limits: the device's listening test is pending.

### ANY-073 -- The front face is decided on screen, after every flip
- Status: FAILED (the first rule), then EXPERIMENTAL (the per-draw rule). Asset system: any
- Finding: The winding measured in vertex space (with the engine's mirrored axis) said "clockwise is front"; drawn that way every model showed its inside, because the renderer's eye space (z forward, left-handed) flips it once more. Decide the front per draw from the model transform's determinant sign (a mirrored placement flips it again) and look at one frame before running a sweep.
- Evidence: Mac: the first try culled every front face (a ship drawn as its inside); the per-draw rule then matched.
- Limits: none known.

### ANY-074 -- Taking a wrong model apart on chosen frames, in one emulator run
- Status: EXPERIMENTAL. Asset system: any
- Finding: An env switch that draws only the matching model unlit / without its skeleton's motion / untextured on listed frames (each frame held for a window capture) answers three hypotheses in one Vita3K run, against the same frames from the Mac. Here: unlit fixed it, the other two did not -- the lighting.
- Evidence: Vita3K + Mac captures.
- Limits: needs frame-exact runs (deterministic input, the same sound setting on both hosts).

### ANY-075 -- Not every small-texture oddity in Vita3K is the mip-chain problem
- Status: FAILED (as an explanation for this case). Asset system: any vitaGL app
- Finding: Turning mipmaps off and turning high accuracy on did not change black areas on a small model; the cause was geometry (see above). Check the mip-chain explanation with a mips-off run before blaming it.
- Evidence: Vita3K captures, mips off / high accuracy on: unchanged.
- Limits: other ports' mip-chain findings stand for their cases.

### ANY-076 -- vitaGL: an RGBA level > 0 given to glTexImage2D is not used
- Status: THEORETICAL (read in the source; not run on the device). Asset system: any vitaGL app
- Finding: In this vitaGL, glTexImage2D with level > 0 on an uncompressed texture calls its own mip generation again (the transfer unit's downscale of the level above) instead of taking the pixels given; an app cannot supply its own RGBA mip levels that way. (Supports another port's Vita3K observation that RGBA mip levels above 0 are ignored.)
- Evidence: reading vitaGL's textures.c (glTexImage2D: level > 0 with a write callback -> gpu_alloc_mipmaps).
- Limits: the vitaGL version in the bench's source tree, late 2026.

### ANY-077 -- Vita3K window captures with Stage Manager on
- Status: EXPERIMENTAL. Asset system: any
- Finding: Stage Manager draws a window in its side strip at thumbnail size, so `screencapture -l` and even ScreenCaptureKit's own-window capture return a tiny picture, and in-app read-back is black in Vita3K. A ScreenCaptureKit tool that brings the emulator's window forward for about a second (by PID) and then gives focus back gets full frames. The tool must start AppKit (NSApplication.shared) or it aborts in CGS_REQUIRE_INIT, and should set its activation policy to prohibited.
- Evidence: Mac: captures at 110x106 vs 960x572 with the window brought forward.
- Limits: it takes focus briefly; ask the machine's owner first.

### ANY-078 -- Ending a Vita3K test run without the crash dialog and without losing logs
- Status: EXPERIMENTAL. Asset system: any
- Finding: Instead of exiting, a test build closes all its files (Vita3K writes a file out only on close), writes a marker file and waits; the script sees the marker and ends Vita3K with SIGKILL on its own PID. Exiting normally goes through Vita3K's shutdown, which crashes; killing without closing first loses the log.
- Evidence: Vita3K: complete logs, no crash reports from these runs.
- Limits: emulator-only behaviour; the device build exits normally.

### ANY-079 -- Free memory drops in whole MiB steps, and the text's 64 KiB slack hides code growth until the pieces are merged
- Status: VERIFIED (the step rule on a real Vita; the merge effect from builds). Asset system: any (vitasdk eboots)
- Finding: An eboot's data segment starts at the next 64 KiB boundary after its text, so a change's text growth first fills that hole and moves nothing. Free user memory + the newlib heap then moves in whole 1 MiB steps with the span. Several changes that each "fit" can push the merged text past a few boundaries and cost a whole MiB step. Budget the SUM of text growth (`readelf -lW`: first LOAD's end against the second LOAD's address) before merging, not each change's span. Also check every app's span on the merged build before keeping a build input (a list that fit each branch alone cost two apps a MiB step once merged).
- Evidence: a maintainers' port (details kept private)
- Limits: The step thresholds depend on the device's total (T in [359.104, 359.23) MiB on the test unit).

### ANY-080 -- A video decoder fed a burst of pictures after a long frame stops producing pictures
- Status: VERIFIED. Asset system: any (hardware AVC decoder)
- Finding: The decoder handles a steady 30 / 60 / 120 pictures per second and idle-then-60 fine. Back-to-back bursts (the catch-up after a long frame) lose pictures and can stall it; the clip then draws black. Feed it at the clip's own pace (a few per call, on the clip's clock, never the process clock), restart a stalled decoder (a new one works after a stall), and hold the last picture.
- Evidence: a maintainers' port (details kept private)
- Limits: Numbers are from one clip size (the game's cutscene); restart/hold were not needed once paced.

### ANY-081 -- A large block from vitaGL's pools late in a run can be refused with tens of MiB free
- Status: OBSERVED. Asset system: any (vitaGL)
- Finding: `vglAlloc` / `vgl_memalign` take one pool (mspace) and try no other, so a large block can fail late even with plenty free in total. Take large fixed blocks right after `vglInit`, give them back when done, and cut what can be cut into small blocks.
- Evidence: a maintainers' port (details kept private)
- Limits: vitaGL versions with this allocator.

### ANY-082 -- A user app can't look up a kernel module's export at run time
- Status: THEORETICAL (the static import is built, not yet run on a Vita). Asset system: any
- Finding: A run-time lookup for a function a kernel plugin exports never finds it from a user app; import it statically (a stub library) and handle its absence at load.
- Evidence: a maintainers' port (details kept private)
- Limits: --

### ANY-083 -- A chain of update zips loses the base install; rehearse a full install on an empty card
- Status: EXPERIMENTAL. Asset system: any
- Finding: Kits shipped as updates over the previous kit carry only deltas, and a paste can't delete or rename (keep file names). After many kits nothing carries the base set any more. Rehearse an install from nothing on an empty virtual card (Vita3K) every so often; check the full file list, not the delta.
- Evidence: Vita3K, 26 Nov: the last kit + its predecessor's install stopped on 5 missing files; ~800 base files came only from an old staged set; the staged managed DLLs were also stale (identity check failed).
- Limits: --

### ANY-084 -- Vita3K as a bench: what it can and cannot tell you
- Status: EXPERIMENTAL. Asset system: any
- Finding: Vita3K is good for an install-from-nothing rehearsal, crashes or hangs at start, memory creep over minutes, game logic and menus, and kit-to-kit picture comparisons (the same emulator on both sides, so its own artifacts cancel). It is not a speed, memory-limit, load-time, plugin or exact-looks bench. It runs much faster than the device (a menu at ~50 fps vs 14-24 on the Vita). It reports the free-memory budget but does not refuse allocations past it, so only the app's own guards catch overruns. It reads the Mac's disk, loads no kernel plugins, never tears (VSync tests show nothing), and its shader translation shows its own artifacts (a missing fade, specks).
- Evidence: Vita3K upstream 5ded8c7 on macOS arm64, 26-27 Nov; reading its SceSysmem source for the memory rule.
- Limits: One Vita3K version.

### ANY-085 -- Vita3K bugs that stop apps with their own JIT or a VM memory block
- Status: EXPERIMENTAL. Asset system: any app with a JIT (sceKernelAllocMemBlockForVM)
- Finding: In Vita3K (upstream 5ded8c7), freeing a VM block erased it from the wrong table and reported the wrong size (a crash on free), and syncing a VM domain invalidated only the calling thread's translation cache, so other threads ran stale code. Both are fixed by small patches in Vita3K's sysmem module; the patches belong upstream (Vita3K is GPL-2.0), not in Shepherd. Vita3K also supports only one immediate GXM context: vitaGL's splash thread opens a second and crashes it, so skip the splash in Vita3K test builds.
- Evidence: Vita3K under lldb (crash at the free; stale-JIT abort); patched build runs the app to its menu.
- Limits: Later Vita3K versions may fix these.

### ANY-086 -- A silent Mac bench for Vita3K
- Status: EXPERIMENTAL. Asset system: any
- Finding: Run Vita3K with its own config at audio volume 0 and `SDL_AUDIO_DRIVER=dummy`, mute the Mac at each run start, and use the tester's own extracted shader compiler module (never a downloaded one).
- Evidence: Vita3K runs 26-27 Nov.
- Limits: --

### ANY-087 -- The Mac's other work can slow the emulated device harness 3-5x
- Status: OBSERVED. Asset system: any
- Finding: With other heavy apps busy, one walk took ~45-50 min instead of ~15, and a boot ~13 min instead of 2.5. Budget a gate list by the pace measured that day.
- Evidence: a maintainers' port (details kept private)
- Limits: --

### ANY-088 -- Process: merge by a note's head, and never pipe a check's verdict
- Status: OBSERVED. Asset system: any
- Finding: A track's computed summary can still say "ready" after its verify round withdrew it; merge by the note's own head. A check behind a pipe (`check | tail && commit`) takes the pipe's status, not the check's.
- Evidence: a maintainers' port (details kept private)
- Limits: --

### ANY-089 -- 15. A rough PhysX budget for one Vita core (to be measured)
- Status: THEORETICAL. Asset system: any (PhysX 4.1)
- Finding: Estimate: one 444 MHz Cortex-A9 core stepping PhysX at 60 Hz can carry about **40-80 awake bodies and ~100 joints** next to a vehicle inside ~5 ms per step, with everything else asleep, kinematic or not spawned. A second core can take islands. Plan an early device go/no-go on exactly this (car, one collapse, one ragdoll) before any big code spend.
- Evidence: none yet. It is an estimate, and the go/no-go is planned as the port's first device kit.
- Limits: a number to test, not to rely on.

### ANY-090 -- 19. Driving controls with no analog triggers
- Status: THEORETICAL. Asset system: any
- Finding: The Vita has digital shoulder buttons only. For a driving game: - R / L as gas and brake, with a short analog ramp, so throttle does not snap on; - an option to use right stick Y as an analog throttle; - the rear touch pad for camera snaps.
- Evidence: none; it is a plan. To be tuned on the device.
- Limits: none.

### ANY-091 -- 21. zsh does not word-split an unquoted variable
- Status: OBSERVED. Asset system: any (macOS bench)
- Finding: On macOS the default shell is zsh. `P="python3 -I tools/x.py"; $P args` fails with "no such file or directory", because zsh does not split `$P` into words. Use a shell function (`m(){ python3 -I tools/x.py "$@"; }`) or an array instead.
- Evidence: Mac. It cost one scan run.
- Limits: bash splits it; zsh only does with `setopt sh_word_split`.

### ANY-092 -- K1-7. vitaGL's legacy pool must be larger than the biggest vertex batch
- Status: EXPERIMENTAL. Asset system: any (vitaGL fixed-function path)
- Finding: With `vglInitExtended(2 MiB, ...)` and fixed-function draws from VBOs of ~2.3 MiB, one huge stray triangle covered most of the screen in Vita3K; with a 24 MiB legacy pool it was gone. Size the pool above the largest single draw's vertex data.
- Evidence: Vita3K A/B (same pack, same app, only the pool size changed).
- Limits: cause inferred from the A/B, not read in vitaGL's source.

### ANY-093 -- K1-8. High cameras need a far-out near plane
- Status: EXPERIMENTAL. Asset system: any
- Finding: A Unity camera's 0.3 m near plane is fine on a PC; a viewer looking down from ~35 m with it z-fought thin layers (sidewalks over terrain) in Vita3K, tearing them. A 2 m near plane removed the tearing.
- Evidence: Vita3K A/B.
- Limits: first-person or close-up cameras need the small near plane.

### ANY-094 -- K1-9. Vita3K: DXT textures with mip chains show stripes (a device flag)
- Status: EXPERIMENTAL. Asset system: any (vitaGL, DXT1 / DXT5)
- Finding: Brick and grass DXT textures drew as pink / white stripes in Vita3K (high accuracy on) while the Mac drew them right; uploading only level 0 changed the stripe pattern. The same family as another port's small-mip noise. Treat as "check on the Vita", never a verdict.
- Evidence: Vita3K window captures, A/B.
- Limits: one emulator build.

### ANY-095 -- K1-11. Bench: Vita3K firmware into a portable copy from the command line
- Status: OBSERVED. Asset system: any
- Finding: `Vita3K -c <copy>/portable/config.yml --firmware PSVUPDAT.PUP` installs into that copy's own card and exits by itself in ~6 s (no game, so no shutdown-crash dialog). Save its first config.yml as the base the run script rewrites.
- Evidence: Mac.
- Limits: the font package is not installed; turn off the missing-firmware warning.

### ANY-096 -- Vita3K's `-r <TITLEID>` validates against the DEFAULT pref-path, before `-c` applies
- Status: EXPERIMENTAL (Vita3K, Mac). Asset system: any
- Finding: Vita3K builds the `-r/--installed-path` title set by live-scanning its DEFAULT pref-path's `ux0/app` at CLI setup -- BEFORE a `-c <config>` with a different pref-path takes effect. An app installed only in a custom/card pref-path fails `-r` with "not in {...}". Install the title into the DEFAULT pref-path's `ux0/app` (a file extract of the VPK is enough to register it for `-r`).
- Evidence: `--help` showed the `-r` set change from `{OTHER}` to `{OTHER,MINE}` the moment the VPK was extracted into the default `ux0/app`; the custom-pref-path install never appeared.
- Limits: this Vita3K build (host app-list behaviour); may differ across Vita3K versions.

### ANY-097 -- Vita3K pops its GUI instead of running headless when a title's content changed since last seen
- Status: EXPERIMENTAL / partially FAILED (Vita3K, Mac). Asset system: any
- Finding: `Vita3K -c cfg -l 2 -r <TID>` boots the app headless on a FRESH first install, but when the VPK's content differs from Vita3K's cached app metadata (`gui-configs/apps-cache.xml`) it opens the Qt GUI to rebuild the cache instead of running the app -- so an automated "rebuild then smoke-test" loop stalls on the GUI. Wiping the app/data dirs and deleting the apps-cache did NOT reliably force headless; the reliable trick is still open (asked a sibling chat).
- Evidence: first run headless (app booted, logged); every post-rebuild run opened the GUI (dark.qss / load_cached_apps), no app boot.
- Limits: this Vita3K build; the fix may be a flag or a cache step we haven't found.

### ANY-098 -- Vita3K read-back framebuffer is black; capture the host window instead
- Status: EXPERIMENTAL (Vita3K, Mac). Asset system: any
- Finding: An in-app `glReadPixels`/framebuffer read-back comes back BLACK under Vita3K (host GL path), so it is useless as a visual check there -- grab the Vita3K host WINDOW instead (enumerate the window id via the OS window list by the emulator's pid, then an off-screen window screenshot). The read-back shot is meaningful only on the real device.
- Evidence: sibling chats' harness note + our own runs; the device is the authoritative look.
- Limits: Vita3K-specific; real hardware read-back is fine.

### ANY-099 -- Vita3K's shared base config is rewritten by concurrent instances; a torn read breaks init
- Status: EXPERIMENTAL (Vita3K, Mac). Asset system: any
- Finding: Vita3K rewrites its base `config.yml` on run/exit, so when several instances share it a mid-write read yields a truncated file and the next launch dies with "Failed to initialise config" (empty title set). Snapshot one complete base config into your own file and derive each run's config from the snapshot, not from the live shared file. Multiple Vita3K instances otherwise run concurrently fine when each uses its own config, title id and card folders.
- Evidence: a run failed "Failed to initialise config" during a concurrent sibling run; a snapshot fixed it.
- Limits: only when instances share the default config path.

### ANY-100 -- A minimal vitaGL app builds + boots in Vita3K; host-measured boot/clocks
- Status: EXPERIMENTAL (Vita3K, Mac; device offline since 2026-11-25). Asset system: any (vitaGL / VitaSDK)
- Finding: A ~130-line vitaGL skeleton (VitaSDK + vitaGL, `ATTRIBUTE2=12` in param.sfo for the extra ~109 MiB main-RAM budget) builds to a VPK and boots in Vita3K: vitaGL comes up at 960x544 MSAA4x, boot-to-first- frame ~0.55 s host-measured, and `scePower*` reports ARM 444 / BUS 222 / GPU 222 MHz (stock profile).
- Evidence: Vita3K run log, our own black-box print lines.
- Limits: emulator timings are host-measured, never a Vita number; clocks are the stock profile here.

### ANY-101 -- Cap a "largest free block" malloc probe -- an uncapped one faults the small post-vitaGL heap
- Status: EXPERIMENTAL (Vita3K, Mac). Asset system: any (vitaGL / VitaSDK)
- Finding: A binary-search "largest malloc" probe with a high bound near full RAM (~360 MiB) faulted (EXC_BAD_ACCESS) once vitaGL had already claimed its pools and left only a small C heap. Cap the probe's upper bound to the realistic remaining heap (tens of MiB), or use a real mem-block API.
- Evidence: Vita3K crash at the probe; capping the bound cleared it, the probe then reported ~48 MiB.
- Limits: depends on how much vitaGL reserves (its RAM threshold).

### ANY-102 -- A glClear before the first vitaGL frame / before a clear-colour can fault; clear inside the loop
- Status: OBSERVED (Vita3K, Mac). Asset system: any (vitaGL)
- Finding: Calling `glClear` once outside/ before the render loop (no `glClearColor` set, before the first frame is properly begun) faulted under Vita3K; doing the first clear inside the frame loop with the clear colour set rendered cleanly. Keep all clears inside the frame.
- Evidence: Vita3K crash right after init on the stray pre-loop clear; removing it ran to timeout, no crash.
- Limits: may be vitaGL-version or Vita3K-specific; re-check on device.

### ANY-103 -- On Vita3K, sceClibPrintf is the reliable crash-pinpoint channel; file logs aren't flushed on a crash
- Status: EXPERIMENTAL (Vita3K, Mac). Asset system: any
- Finding: A file log written with `sceIoWrite` is not flushed when the app crashes (no clean close), so it comes back empty -- but Vita3K captures `sceClibPrintf` LIVE in its own run log. Mirror your black-box lines to `sceClibPrintf` and instrument each init step ("step A...", "step B...") so the last printed line names the faulting call.
- Evidence: empty file log after a crash vs a full live print trace in the Vita3K run log that pinpointed each fault.
- Limits: real-device logging flushes differently; keep the file log for clean runs.

### ANY-104 -- PC-reference games under CrossOver: silent frame capture works, synthetic input does not
- Status: EXPERIMENTAL / partially FAILED (Mac). Asset system: any (Windows game via CrossOver/wine on macOS)
- Finding: To capture a PC reference game running under CrossOver/wine on a Mac, a read-only `screencapture` of the active display grabs clean frames when the game is the front window. But you CANNOT drive it with synthetic input: the wine window reports "no frontmost app" to macOS, so automated keystrokes are rejected, the window is absent from the accessibility list, and it sits on a Space that full-screen control won't follow (true in both fullscreen and windowed). Navigation for reference capture must be human-driven.
- Evidence: capture succeeded repeatedly; synthetic key injection failed with the focus-anomaly error in both window modes.
- Limits: CrossOver/wine specific; a native Mac build would behave normally.

### ANY-105 -- A wine game's own console log flushes on clean shutdown, not live
- Status: OBSERVED (Mac, reading files). Asset system: any (Windows game via CrossOver/wine)
- Finding: A Windows game's text console log under wine is written out on clean shutdown, not continuously; after a crash or a kill it stays frozen at the previous session's end. Don't trust "the log didn't change" as proof the engine didn't run -- confirm with the process list or a fresh clean exit.
- Evidence: the log stayed at a prior session's shutdown line through several launch attempts.
- Limits: depends on the game's own log-flush policy.

### ANY-106 -- Anti-cheat safety for reading a live PC reference game
- Status: VERIFIED (process rule). Asset system: any (online game with anti-cheat)
- Finding: When a PC reference game runs an anti-cheat, reading the game's OWN output is safe and sufficient for a port's reference: its console log, in-game console, config files, and screenshots of its own frames. Never attach a debugger, scan or read the running process's memory, or inject/hook -- that risks the owner's account. Stay out of live matchmaking; use the menu / offline spaces only.
- Evidence: policy applied throughout reference capture; no process introspection used.
- Limits: anti-cheat behaviour varies; when unsure, read files only.

### ANY-107 -- A deterministic, load-in-place pack keeps re-converts reproducible and loads cheap
- Status: EXPERIMENTAL (Mac); the on-device load is a later kit.. Asset system: any
- Finding: Write the Vita pack with entries in sorted order and every reference as a byte OFFSET (never a pointer): conversion is reproducible (same install -> same bytes, a stable sha256) and the device can load the file in place (one read, no parse). Hash the UNCOMPRESSED pack so the fingerprint doesn't depend on a compressor's version.
- Evidence: two converter runs produced an identical sha256 (Mac).
- Limits: per-asset conversion still has to be deterministic too.

### ANY-108 -- Content-fingerprint cache: skip the convert when the install is unchanged
- Status: EXPERIMENTAL (Mac). Asset system: any
- Finding: A coarse whole-install fingerprint (the version file + the directory archive's size & mtime, which a patch always rewrites) lets the converter skip entirely when nothing changed and rebuild after a patch -- cheap, and the basis for a per-asset bake cache later.
- Evidence: a second run skipped on a fingerprint match (Mac).
- Limits: coarse (whole-install); per-file is the refinement.

### ANY-109 -- Version-gate the converter for a frequently-patched engine
- Status: VERIFIED (reading files). Asset system: any (live-service engine)
- Finding: A live-service game patches its content constantly (a build seen twice-changed within a month). Read the build id from the install's version file, keep a set of builds the converter was checked against, and WARN (never hard-block) on an unknown build while recording the exact build in the pack header + log -- so a patch never silently yields a bad pack and never blocks the user.
- Evidence: faked unknown-version run prints the warning and still converts (Mac).
- Limits: the warning is only as good as the "known builds" list is kept current.

### ANY-110 -- Pin the SDL audio mixer thread off the game's core
- Status: VERIFIED (real Vita) for the pin; no A/B of the frame-time gain.. Asset system: any SDL2 app
- Finding: SDL's mixer thread runs at high priority and may land on the game's core. Pin it from its first callback: core 3 if the system grants it, else core 0, and log the result.
- Evidence: real Vita: the log reads "audio mixer pinned to core 3" in six sessions (2026-11-20 .. 11-25).
- Limits: core 3 needs the 4th-core unlock (VH-002); without it the fallback is core 0.

### ANY-111 -- Host instruction counts predict Vita time; host milliseconds don't
- Status: OBSERVED (two device logs against host counts). Asset system: any (measured on a bytecode VM)
- Finding: the desktop build's instructions per frame tracked the device's step time at about 5-6 ms per million instructions (444 MHz Cortex-A9); desktop wall-clock milliseconds did not. Count instructions on the host, confirm in the device log.
- Evidence: 3.45 M/frame on the host vs 20-29 ms on the device (2026-11-04); ~2.25 M vs 8-13 ms (2026-11-22).
- Limits: memory-bound work (picture unpacking, big copies) scales differently.

### ANY-112 -- Don't judge frame pacing on the Mac
- Status: OBSERVED (Mac). Asset system: any
- Finding: a real-time 30 fps pacing run on the Mac showed 40-55 gaps over 40 ms per 10 s with worst game steps of 1-2 ms; an older build showed the same. It's the Mac's sleep timing, not the code. Judge pacing on the device's vblank counter.
- Evidence: Mac, two builds, same result (an earlier Mac run the same day had 0-2 gaps).
- Limits: n/a

### ANY-113 -- Widescreen shows past the end of a level
- Status: OBSERVED (real Vita); fix THEORETICAL. Asset system: any 2D game widened past its design
- Finding: where a level ends by stopping the camera and walking the character off in screen space, a wider view shows floor the designers never meant to be seen past the exit. Plan: when the camera stops, glide the view so the right edge lands where the old one was.
- Evidence: real Vita screenshot.
- Limits: levels with their own end-camera code need their own handling.

### ANY-114 -- Animations drawn as opaque patches of the old background show as squares once the background is restored
- Status: OBSERVED (real Vita), fix EXPERIMENTAL (host). Asset system: any 2D game (art restoration)
- Finding: some animated sprites are opaque rectangles cut from the original background with the character in them. Restore the background and the patch shows as a square. Fix: per frame, find the moving parts by differencing against the original empty background, upscale those, and lay them over a patch cut from the restored background.
- Evidence: the owner saw the square on the real Vita; host frame after the fix shows none.
- Limits: rerun after any change to the background art.

### ANY-115 -- Upscaling animation sets: one fixed upscaler for every frame
- Status: OBSERVED (host). Asset system: any 2D game
- Finding: a frame-by-frame AI restore, or a per-frame fit onto the original's outline, jitters in motion (one frame fit at 0.4 deg / -1.6 %), and one restored frame among originals pops once per cycle. A deterministic upscaler (same input, same output) run on the whole set keeps frames consistent; bleed edge colours into transparent pixels first and run alpha through the same network.
- Evidence: host: on one test frame the AI restore drifted more in colour than a straight upscale (median dE 6.1 vs 5.1); sets upscaled straight drift 1.0-1.3.
- Limits: a straight upscale is softer than a hand restore.

### ANY-116 -- Colour-match every AI restore to the original
- Status: OBSERVED (host). Asset system: any
- Finding: AI restores shift colour (warmer, redder, darker). Measure each restore shrunk to the original's size, in Lab, after blurring both by a few original pixels (colour drift, not detail), then apply a soft per-pixel gain map in linear light. Straight upscales of the original barely drift and can skip it. Keep the unmapped masters and write mapped copies.
- Evidence: host: drift 5-13 -> 0.3-4.5 on restores; 0.2-1.3 on straight upscales. On sprites under ~35 px the measure is dominated by edge pixels.
- Limits: for widened art, see the edge-vignette gotcha above.

### ANY-117 -- Film grain as one blended quad
- Status: EXPERIMENTAL (host; shipped in device builds, no device check). Asset system: any vitaGL renderer
- Finding: a full-screen quad of a 256x256 noise tile with blend `DST_COLOR, SRC_COLOR` (2 x noise x picture; mid-grey changes nothing) adds grain that hides upscale smoothness, for one draw.
- Evidence: host: +-7.9 % per pixel at medium, mean unchanged.
- Limits: a matter of taste; off by default.

### ANY-118 -- vita-elf-create: "Cannot allocate N bytes for SCE data at end of segment 0; segment 1 overlaps"
- Status: VERIFIED (reproducible build). Asset system: any vitasdk build
- Finding: vita-elf-create needs ~4.5 KiB free after the code segment, and the data segment starts at the next 64 KiB boundary. A build whose code ends just short of that boundary fails with this error. Pad the code segment (an 8 KiB array kept alive in main) to move its end, and change the pad size if it comes back.
- Evidence: the build failed, padded builds succeeded and ran on the real Vita.
- Limits: n/a

### ANY-119 -- Bench: one portable Vita3K per port
- Status: EXPERIMENTAL. Asset system: any
- Finding: A copy of the patched Vita3K app with a `portable/` folder beside it (its own config.yml, its own card: firmware os0 / vs0 copied, the owner's own runtime shader compiler in ur0:data, nothing else) lets each port smoke-test without waiting for, or touching, other ports' cards. Silence: `audio-volume: 0` in that config + `SDL_AUDIO_DRIVER=dummy` + the Mac muted. Install = unzip the VPK into `ux0:app/<TITLE>` and paste the kit's data folder, exactly as the kit zip says.
- Evidence: a maintainers' port (details kept private)
- Limits: Vita3K's speed, memory limits and GPU translation are not the Vita's.

### ANY-120 -- A Stage Manager thumbnail or a locked screen leaves only a ~110 px image of a background window
- Status: EXPERIMENTAL. Asset system: any (macOS bench)
- Finding: With macOS Stage Manager on, a window that is not in the front stage is shrunk to a side thumbnail, and macOS keeps only that thumbnail-sized image of it: `screencapture -l <id>` and ScreenCaptureKit (desktop-independent window, any requested size) both return ~110 px. A locked screen does the same. Capture while the window is in front (bring it forward for ~2 s and give the focus back), and detect a locked screen (front process `loginwindow`) to say "no capture" instead of saving a thumbnail. ScreenCaptureKit from a command-line tool also needs `NSApplication.shared` touched first (else a CGS_REQUIRE_INIT assert).
- Evidence: Mac: one capture at full size (960x576) while the window was in front; the next ones 110 px; the bounds API reported the thumbnail size.
- Limits: macOS 14+ with Stage Manager; windows on other Spaces may behave differently.

### ANY-121 -- Vita3K (this patched macOS build) crashes in its own exit path after an app closes
- Status: EXPERIMENTAL (VITA3K only). Asset system: any
- Finding: After a vitaGL app quits cleanly (sceKernelExitProcess), Vita3K logs "Game closed", then hits EXC_BAD_ACCESS in its relaunch / exit handling and either dies (exit code -5) or hangs. Treat everything after `[on_game_closed]` as Vita3K's own exit, not an app error; a smoke script should stop the process once the app's own log says it quit.
- Evidence: Vita3K on the Mac, every run of one app (5 runs).
- Limits: one build of Vita3K.

### ANY-122 -- vitaGL in Vita3K: frame read-back stays black even with surface sync on
- Status: FAILED (in Vita3K); untested on the device. Asset system: any (vitaGL)
- Finding: Reading the frame back inside the app (glReadPixels before the swap, or the display's own framebuffer from sceDisplayGetFrameBuf after the swap and two vblanks) returns all-black pixels in Vita3K, also with `disable-surface-sync: false`. Keep the read-back for the device; on the Mac bench take the picture from the emulator's window.
- Evidence: Vita3K on the Mac: both read-back paths, mean colour 0,0,0.
- Limits: one Vita3K build and config (`memory-mapping: double-buffer`).

### ANY-123 -- vitaGL takes precompressed DXT mip chains one level at a time (level 0 first)
- Status: THEORETICAL (from source) + an open VITA3K question. Asset system: any (vitaGL)
- Finding: Current vitaGL source: `glCompressedTexImage2D` for DXT1 / DXT5 on GL_TEXTURE_2D accepts level 1, 2, ... after level 0 (each call grows the texture and re-initialises the GXM descriptor; re-uploading level 0 discards the chain); a skipped level is left uninitialised but still counted. glGenerateMipmap refuses compressed formats. Upload every level in order, each with its own size, and set the mipmap MIN_FILTER after the uploads. A one-call alternative is vglSetupTexture with an already-swizzled chain.
- Evidence: reading vitaGL's source (textures.c, gpu_utils.c). In Vita3K a scene uploaded this way shows noise on distant surfaces (the small levels); whether that is the emulator's texture cache or the vitaGL build is not settled yet (A/B ready).
- Limits: vitaGL master as of 2026-11; older builds may differ.

### ANY-124 -- A fixed-function pipeline and translated shaders can share one vitaGL / GL 2.1 frame
- Status: EXPERIMENTAL. Asset system: any (vitaGL, GL 2.1 compatibility)
- Finding: Materials whose shaders did not translate can stay on the fixed-function path in the same frame. Switch per draw: generic attribute arrays on + client arrays off for the shader draw, the reverse for fixed function; re-set the fixed-function texture state after any shader draw. On the Mac's compatibility profile generic attribute 0 overrides glVertexPointer, so it must be disabled before a fixed-function draw.
- Evidence: Mac: one frame, 151 shader draws + 3 fixed-function draws.
- Limits: per-draw state changes cost; fine for a viewer, measure on the device.

### ANY-125 -- A size check cannot see two same-sized fields swapped: read values too
- Status: EXPERIMENTAL. Asset system: any (hand-built layouts)
- Finding: Exact-size proofs miss order errors between fields of the same size. Read a few objects' values with the layout and check they make sense (names, texts, sizes, references) -- or compare with an object read by hand earlier.
- Evidence: Mac: values of three script classes read as expected; one matches an earlier hand reading.
- Limits: spot checks, not proof.

### ANY-126 -- A Steam PC build may need an "offline Steam", not a missing one
- Status: VERIFIED (Mac). Asset system: any PC game on a Steam wrapper DLL
- Finding: answering every Steam entry "not available" is not enough when the game has no no-Steam path (here: the language comes only from Steam, and saves live only in Steam Cloud). Forward the wrapper's P/Invokes through the icall seam and answer them as an offline Steam: startup succeeds, app id, the system language, a licence, cloud files kept in the save folder; achievements and stats do nothing. The game's code stays unpatched.
- Evidence: Mac: the menu starts, a new game writes its save through the cloud API (XML), the scene loads; 0 exceptions.
- Limits: only the entries the path calls are answered by hand; the rest answer defaults.

### ANY-127 -- Vita3K host crash in the shader path: config toggles that did not stop it
- Status: FAILED (each toggle); the crash is OPEN. Asset system: vitaGL GLSL-ES path in Vita3K (patched build, Mac)
- Finding: an app that draws ~78 run-time-compiled programs crashes Vita3K itself (null+0x6A) intermittently. NOT fixed by any of: `async-pipeline-compilation: false`, the texture cache off, high accuracy on / off, no cubemaps bound, no additive light passes, a smaller app heap. (A later app with the same renderer replaying recorded frames ran 360 frames clean; cause still unknown.)
- Evidence: a maintainers' port (details kept private)
- Limits: one Vita3K build; the device decides.

### ANY-128 -- lldb attach to a running Vita3K for a host backtrace
- Status: FAILED (not retried with the prompt approved). Asset system: host-mac
- Finding: `lldb -p <pid>` on the running Vita3K answered "could not pause execution" (after a reboot; a Developer Tools / debugging permission prompt is the likely cause). No backtrace without the owner approving that prompt.
- Evidence: a maintainers' port (details kept private)

### ANY-129 -- vitaGL depth textures for _CameraDepthTexture
- Status: FAILED (both formats). Asset system: vitaGL (the SDK build here), Vita3K
- Finding: glTexImage2D with GL_DEPTH_COMPONENT or GL_DEPTH_COMPONENT32F (GL_FLOAT) -> GL_INVALID_VALUE (0x501); attaching it as the FBO's depth -> GL_INVALID_ENUM (0x500). Worse, without a check the target is left with NO depth buffer. Fallback in place: a depth renderbuffer (occlusion right, no depth texture). Candidates not tried: Unity's RGBA-encoded depth pass, linear depth in alpha.
- Evidence: a maintainers' port (details kept private)
- Limits: this vitaGL build; real hardware not tried (the card is out).

### ANY-130 -- SSAO with a correct depth-normals input still flattens to ~0.5
- Status: FAILED (open); SSAO off by default (`ROOM_FX_SSAO=1` turns the arm on)
- Finding: the game's SSAOEffect (5 passes: AO low / mid / high, blur, composite = source x AO^power) multiplies the whole picture by ~0.52 uniformly. Not yet found which stage flattens it; next: dump the AO target after pass 0 and after the blur.
- Evidence: a maintainers' port (details kept private)

### ANY-131 -- DOF34 bokeh through DrawMeshNow
- Status: FAILED (open)
- Finding: the bokeh pass draws (Hidden/Dof/Bokeh34 via the GLSL bridge) but washes the menu white and weakens the blur. Not diagnosed. Off by default (ROOM_FX_BOKEH=1).
- Evidence: a maintainers' port (details kept private)

### ANY-132 -- LightShafts (epipolar volume lights) half-supported
- Status: FAILED (open)
- Finding: needs MRT (its coordinate pass writes gl_FragData[0] and [1]), float render targets, and a shadow-map camera rendered with a replacement shader; without them it blacks the picture out. Off by default (ROOM_FX_SHAFTS=1).
- Evidence: a maintainers' port (details kept private)

### ANY-133 -- vitaGL's fixed-function lighting: up to 8 lights, positional with attenuation, no spot cone
- Status: THEORETICAL. Asset system: any (vitaGL)
- Finding: vitaGL's fixed-function path builds its lighting shader with up to 8 lights (`lights_num`): ambient, diffuse and specular per light, positional or directional, constant/linear/quadratic attenuation, and `GL_NORMALIZE`. There is no spot cutoff, so spots act as point lights. There is no `glLightf`: pass attenuation through `glLightfv` with a single float.
- Evidence: reading the vitaGL library and header in vitasdk (the June build). Not yet run in Vita3K or on a Vita.
- Limits: one shader variant per light count; on the device each is compiled at run time (cost unmeasured).

### ANY-134 -- Reuse another repo's engine code by pinned export + patch files, never by editing it
- Status: EXPERIMENTAL. Asset system: any
- Finding: `git archive <pinned commit> <dir>` into a git-ignored folder, then apply the port's own patch files. The port builds against a fixed engine snapshot, the engine repo is never edited, and the patch is the whole, reviewable difference for the engine owner to take or not.
- Evidence: Mac. The engine moved on during the kit; the build didn't.
- Limits: re-pinning means re-checking the patch applies.

### ANY-135 -- Copy from a sibling port's commit, not its working tree
- Status: OBSERVED. Asset system: any
- Finding: A sibling port was partway through its next kit with uncommitted format changes, so files copied from its working tree came with a newer, incompatible pack layout. Take shared files from a named commit (`git show <commit>:<path>`) and record the commit in the copy's header.
- Evidence: a maintainers' port (details kept private)
- Limits: none.

### ANY-136 -- vitaGL (June build) fixed-function lighting draws black in Vita3K
- Status: EXPERIMENTAL. Asset system: any (vitaGL fixed function)
- Finding: A viewer that draws fine on Mac GL drew a black frame in Vita3K once the lighting state was set. Bisected with switch files: with the normal array, `GL_NORMALIZE`, colour material and the light-model ambient all off it draws; colour material alone is fine; with the normal array and `GL_NORMALIZE` on it is black. The two weren't separated further. All `glGetError` checks returned 0.
- Evidence: Vita3K (patched build, high accuracy on), short runs, window captures. Not seen on a Vita.
- Limits: one vitaGL build (June 2026 in vitasdk). The device may differ. Real shaders sidestep it.

### ANY-137 -- DXT in Vita3K: red block noise with the full chain, black with level 0 only
- Status: EXPERIMENTAL (open). Asset system: any (vitaGL + Vita3K)
- Finding: DXT1/DXT5 textures uploaded level by level with `glCompressedTexImage2D` (mip-dropped chains) show as red/black block noise on every surface in Vita3K, and as black when only level 0 is uploaded. The same data draws correctly on the Mac. A sibling port saw the noise only on distant surfaces. Suspects: this vitaGL build's per-level DXT upload, or Vita3K's texture cache. The texture-cache A/B couldn't run because Vita3K crashed at start.
- Evidence: Vita3K, window captures.
- Limits: Vita3K only. The device decides.

### ANY-138 -- Vita3K can crash in its own code 2 s into a run
- Status: OBSERVED. Asset system: any (Vita3K, patched Mac build)
- Finding: About 1 run in 4 ended 2 seconds in with Vita3K's own signal handler (an unhandled host access at 0x61 / 0x6A) before the app drew. The same fault is open in a sibling port. A retry passed. Each crash may put a "quit unexpectedly" dialog on the owner's screen, so keep bisect runs few and short.
- Evidence: Mac, Vita3K logs.
- Limits: this Vita3K build.

### ANY-139 -- An exact-end layout check passed with two fields in the wrong order: check values too
- Status: OBSERVED. Asset system: any reader driven by hand-written layouts
- Finding: A Unity 5.3 component layout had an int16 at the end where the real file has an int in the middle. Both orders are the same total size, so every object still ended exactly, and the two-shift negative control still passed. The values gave it away: a priority of 257 (two bools read as one short), an intensity of 1.8e-40 (an int read as a float), and a zero-width box. Fix: after a layout proves exact, print a few fields whose sane range is known.
- Evidence: Mac. With the fixed order, the values are sane and the checks still pass.
- Limits: none; applies to any size-only check.

### ANY-140 -- Linear colour on vitaGL: decode in the shader per sampler, encode at the end
- Status: EXPERIMENTAL (needs the device; the GXM gamma-mode fetch is the cheaper alternative to probe on hardware). Asset system: any linear-space game on a GPU path without sRGB textures/targets (vitaGL)
- Finding: Each fragment program gets a uniform flag per sampler unit ("this texture is sRGB": decode the exact sRGB curve after the fetch) and an output flag (encode at the end). The host sets them per draw from the texture's colour-space flag. The engine's grey default texture counts as sRGB. HDR reflection cubes stored as RGBM are sRGB-flagged (usage mode 5): decode them with x = 5^2.2 and y = 2.2 while the sampler linearises rgb. The caveat: additive light passes then add in encoded space, which is exact only where one light adds to black.
- Evidence: Mac. Normal maps 0 of 34 flagged sRGB; the HDR cubes flagged sRGB + RGBM. The A/B against the gamma look is clearly different.
- Limits: blending isn't linear.

### ANY-141 -- Vita3K on Mac: a crash inside the GPU driver's blit during Vita3K's texture upload
- Status: OBSERVED. Asset system: any (Vita3K, patched Mac build, MoltenVK)
- Finding: With many textures bound per draw (normal, specular, occlusion maps, compressed cube faces), Vita3K died right after the first frame or during shader compiling, in 6 of 9 runs. macOS's crash reports show the faulting thread inside the GPU driver's blit (`copyFromBuffer:...toTexture:`), called from MoltenVK's buffer-to-image copy (`MVKCmdBufferImageCopy`). That is Vita3K's host-side texture upload, not the guest app. A sibling port's open "null + 0x6A" crash during its shader path is likely the same thing. The same app with only base textures ran clean.
- Evidence: Mac, `~/Library/Logs/DiagnosticReports/Vita3K-*.ips` (the faulting thread's frames).
- Limits: this Vita3K build on Apple GPUs; the device is unaffected by definition.

### ANY-142 -- vitaGL + Vita3K: translated programs compile, but geometry comes out scrambled
- Status: EXPERIMENTAL (open). Asset system: vitaGL GLSL ES path in Vita3K
- Finding: All 155 translated programs compiled on the Vita's own compiler and every draw ran, but the picture was scrambled geometry. The fixed-function path on the same vertex buffers was right. Ruled out: attribute locations (the program reports them as bound) and missing attribute components (now set explicitly). Not yet tested: whole-array `glUniform4fv` uploads (now one element at a time, as Shepherd does).
- Evidence: Vita3K window captures.
- Limits: Vita3K only. The device decides.

### ANY-143 -- FAILED: spelling out missing vertex-attribute components did not fix scrambled geometry in Vita3K
- Status: FAILED (Vita3K, one run). Asset system: any (vitaGL GLSL ES path in Vita3K)
- Finding: Vertex programs that read a 3-component position or a 2-component UV as vec4 were changed to build (x, y, z, 1) and (u, v, 0, 1) themselves (D3D9's rule for missing components) instead of relying on the GL default. The Vita3K picture stayed scrambled, so attribute defaults are not the cause.
- Evidence: Vita3K, one window capture before and one after (same pack, same switches).
- Limits: kept anyway: it is D3D9's rule and costs nothing.

### ANY-144 -- FAILED: per-program attribute locations did not fix it either
- Status: FAILED (Vita3K, one run). Asset system: any (vitaGL GLSL ES path in Vita3K)
- Finding: Pointing each attribute array at the location the linked program reports (per program, per draw) instead of fixed bindings changed nothing: the program already reported its attributes at locations 0-5.
- Evidence: Vita3K, the app's log (the locations) + one capture.
- Limits: kept anyway (it is correct GL).

### ANY-145 -- Cross-check: the scrambled shader-path picture matches the Vita3K "spikes" other chats met; their fixes are the next A/B
- Status: THEORETICAL. Asset system: any (vitaGL in Vita3K)
- Finding: Sibling entries describe the same symptom: a non-zero byte offset into a bound index buffer (fixed by client-pointer indices), 16-bit indices above 32767 read as signed, and sub-meshes indexing into one shared vertex buffer (fixed by per-draw buffers rebased to 0). This port draws sub-meshes at a non-zero index-buffer offset into a per-mesh vertex buffer, 16-bit. The odd part: the fixed-function path uses the same buffers and offsets and draws right, so if it is the same fault it hits the programmable path only. Next A/B: client-pointer indices on the shader path, then a check for meshes above 32767 vertices.
- Evidence: reading the entries (another port's note, another port's note, another port's note) and this port's draw code; not run yet.
- Limits: Vita3K only until the card.

### ANY-146 -- A fresh portable Vita3K copy: write pref-path before `--firmware`, and wait for 100 %
- Status: OBSERVED. Asset system: any
- Finding: The first start of a new portable Vita3K copy writes a default config.yml with an empty `pref-path`. A `--firmware` install then dies at once (boost::filesystem::create_directories: Invalid argument). Write pref-path (plus muted, high accuracy and the firmware warning off) into that copy's config.yml while it is closed, and run `Vita3K -c <config.yml> --firmware <PUP>`. The process keeps running after the install, so wait for the log's "Firmware installation progress: 100%" before ending it with SIGKILL on its own PID.
- Evidence: Mac. The first install died in 2 s. With pref-path written it finished in 11 s.
- Limits: the patched build on the owner's drive; other builds may name the key differently.

### ANY-147 -- Vita3K host crash "Unhandled access to 0x69/0x6A" also hits plain fixed-function vitaGL apps; not the shader cache
- Status: OBSERVED (intermittent; cause unknown). Asset system: any (vitaGL apps under Vita3K on the Mac)
- Finding: Vita3K can crash on its own side right after an app's first frame (signal_handler: a null pointer plus a small offset in host code). In one Vita3K copy, an app passed 9,000 frames once and then crashed 2 s in on 2 back-to-back runs an hour later, with the same app, pack and config. Clearing the copy's shader cache made no difference. It also hits an app that uses no custom shaders (fixed-function GL through vitaGL), so it is not tied to translated shaders. Treat it as a Vita3K-only flag, never a verdict on the app.
- Evidence: Vita3K on the Mac, patched build, high accuracy on.
- Limits: needs a host backtrace to go further.

### ANY-148 -- vitaGL: a cube-map texture call raises GL_INVALID_ENUM that the next upload gets blamed for
- Status: OBSERVED (Vita3K; whether the device raises it too is untested). Asset system: any (vitaGL apps)
- Finding: One of the cube-map set-up calls (TexParameteri on GL_TEXTURE_CUBE_MAP or the mip generation) leaves GL_INVALID_ENUM pending in vitaGL. A loader that checks glGetError after each texture upload then reports the NEXT texture as failed. Clear the error after cube set-up and drain glGetError before each upload you check.
- Evidence: Vita3K. 5 "failed" DXT5 textures were each the one right after a cube texture; with the error cleared, 0 failed.
- Limits: which exact call raises it was not isolated.

### ANY-149 -- Vita3K on macOS runs Vulkan (MoltenVK); its host crash after frame 0 also shows as a pipeline-creation failure
- Status: OBSERVED (cause unknown). Asset system: any
- Finding: The intermittent Vita3K host crash ("Unhandled access to 0x6x" right after an app's first frame) once showed instead as `vk::Device::createGraphicsPipeline: ErrorInitializationFailed`, which points it at Vita3K's Vulkan pipeline path. - Ruled out: Vita3K's host shader cache, vitaGL's GXP cache on the virtual card, and custom shaders (a fixed-function vitaGL app crashes too). - The config's OpenGL backend switch did not take on this macOS build, which ran Vulkan anyway. - Gotcha: a config edit written as `open(f,'w').write(re.sub(..., open(f).read()))` truncates the file before reading it. Read first.
- Evidence: Vita3K on the Mac, 6 runs, same copy.
- Limits: a host backtrace is the next step.

### ANY-150 -- Stock libvorbis gives only ~25 distinct setup headers per channels / rate: an unmatched CRC means another encoder build
- Status: OBSERVED. Asset system: FMOD FSB5 Vorbis
- Finding: across the whole quality range (-0.1 to 1.0) libvorbisenc 1.3.x makes about 25 distinct setup headers for mono 44.1 kHz; a 0.0001 quality grid adds nothing over a 0.01 grid. If a bank's setup CRC is not among them, no quality will match: the bank was made by a different encoder build (another libvorbis version, or FMOD's own tables).
- Evidence: Mac, Homebrew libvorbis 1.3.x; 25 distinct setups mono 44.1 kHz.

### ANY-151 -- FAILED: bitrate-managed encoding and the lowpass control to match an unknown FSB5 setup
- Status: FAILED. Asset system: FMOD FSB5 Vorbis
- Finding: `vorbis_encode_init` (bitrate-managed, nominal 8-512 kbps) gives the SAME setup headers as quality mode (24 of 24 overlap, mono 44.1 kHz), and `OV_ECTL_LOWPASS_SET` (2-50 kHz, every quality) does not change the setup header at all. Neither reaches a setup that quality mode misses.
- Evidence: Mac; ~11,000 encoder inits, 0 new setups.

### ANY-152 -- FAILED: decoding an unmatched-setup clip with the nearest stock setup (and how to tell)
- Status: FAILED (the nearest-setup decode); the bit-position test EXPERIMENTAL (Mac). Asset system: any Vorbis
- Finding: libvorbis decodes a stream with WRONG codebooks "without errors": 0 bad packets and never a read past a packet's end, often a plausible length and level. Not evidence. A stricter test: after `vorbis_synthesis`, `vorbis_block.opb` (offset 8: endbyte, endbit; storage at 40) says where the decode stopped reading; with the right setup every packet ends inside its last byte. The stock setups nearest the unknown one left packets ending early (loose) or decoded to +32 dBFS noise; none ended every packet exactly.
- Evidence: Mac; control = a clip whose setup is known: 0 loose packets with its own setup.
- Limits: a wrong setup can still decode a few quiet packets identically (shared codebooks); judge over the whole clip.

### ANY-153 -- sa_check: `--cap-ms` must be a multiple of 16 ms
- Status: OBSERVED (Mac). Asset system: any (Shepherd's shepaudio check tool)
- Finding: sa_check stops held (looping / long) events only when its frame counter equals cap x 48 exactly, and it steps 256 frames; a cap like 1500 ms (72,000 frames) is never hit, so every held event reports "never STOPPED". Any multiple of 16 ms works (the default 6000 does).
- Evidence: Mac: --cap-ms 1500 -> 2,438 "never stopped"; 1600 -> 0.

### ANY-154 -- 3D close-up games outgrow Vita video memory at a 512 texture cap
- Status: THEORETICAL. Asset system: any
- Finding:  - A 3D game built from many close-ups can have more texture in one scene than the Vita's ~110 MiB of video memory, even with every texture capped at 512. - Plan a residency manager from the start: load by current view, drop the least recent, cap background textures at 256, spill to main RAM. - A 1024 cap was about 3x over.
- Evidence: Mac sums of Vita-format sizes per scene: 106-150 MiB at 512.
- Limits: paper sums; the device measures from the first device kit.

### ANY-155 -- Mac bench: two silent tool traps
- Status: EXPERIMENTAL. Asset system: any
- Finding:  - `ilspycmd` on Apple Silicon fails on an x64 hostfxr unless DOTNET_ROOT points at the arm64 .NET install. - In zsh an unquoted `grep --include=*.cs` glob matches nothing and returns empty without an error. Quote it, and sanity-check a zero count.
- Evidence: Mac, hit both during Gate 0.
- Limits: Mac with zsh only.

### ANY-156 -- vitaGL (June build): a non-zero byte offset into a bound index buffer object is unreliable
- Status: EXPERIMENTAL. Asset system: any (vitaGL / GXM rendering)
- Finding: With a vertex VBO and an index buffer object both bound, `glDrawElements` with a non-zero `indices` byte offset (drawing a sub-mesh that does not start at index 0) drew garbage on the Vita path, while the same call on desktop GL was correct. Every multi-sub-mesh mesh (static-batched combined meshes, and any mesh split into material slices) smeared across the screen.
- Evidence: Vita3K (Mac host). A multi-sub-mesh mesh drawn in isolation garbled with the IBO offset and drew correctly from a client pointer; single-sub-mesh meshes (offset 0) were always fine, which is why an earlier port with mostly offset-0 meshes never saw it.
- Limits: seen on one vitaGL build; a newer vitaGL may honour the offset. It does NOT fix the separate full-scene limit below (a whole heavy chapter garbles either way in Vita3K); verify both on the real device.

### ANY-157 -- GXM / vitaGL treat 16-bit indices as signed: use 32-bit above 32767
- Status: EXPERIMENTAL. Asset system: any (vitaGL / GXM)
- Finding: A mesh drawn with 16-bit indices renders correctly only while every index is <= 32767. An index of 32768 or more wraps negative on the Vita and the whole mesh explodes from the origin; desktop GL reads the same indices as unsigned and looks fine, so it hides on the Mac. The split was exact: a 26k-vertex mesh drew, a 63k-vertex mesh exploded.
- Evidence: Vita3K (Mac host). Two static-batched meshes, identical draw path; only the one above 32767 exploded, and widening it to 32-bit fixed it.
- Limits: one vitaGL build; verify on the real Vita when the card is back.

### ANY-158 -- Vita3K first-run crash: Metal can't disable primitive restart
- Status: OBSERVED. Asset system: any (Vita3K on Apple Silicon / MoltenVK)
- Finding: On a fresh card with an empty shader cache, the first run of an app sometimes crashes during the first draw (`EXC_BAD_ACCESS`, after a `VK_ERROR_FEATURE_NOT_PRESENT: Metal does not support disabling primitive restart` warning). A second run, with the shader cache now warm, starts cleanly. So a one-off first-run crash is not an app failure.
- Evidence: Vita3K (Mac host), several runs; always the first run on a cold cache, never the second.
- Limits: Apple Silicon / Metal backend; a warm shader cache avoids it. Pre-warm the cache (one throwaway run) before a smoke check that must pass first time.

### ANY-159 -- Unattended Vita3K runs: the analog sticks read 0, not centre
- Status: EXPERIMENTAL. Asset system: any (Vita3K)
- Finding: With no controller mapped, `sceCtrlPeekBufferPositive` returns the analog sticks as 0, not 128 (centre). Code that maps `(value - 128) / 128` and applies a deadzone reads that as a full stick push, so an unattended run (a smoke check) drifts the camera / player every frame. Freeze camera/player movement when running unattended, or clamp the sticks to centre.
- Evidence: Vita3K (Mac host): an unattended viewer drifted its camera into the geometry until the freeze guard was added.
- Limits: Vita3K only; a real pad on the device centres at 128.

### ANY-160 -- Vita3K garbles a very heavy scene while each mesh alone is fine (confirm on device)
- Status: OBSERVED (Vita3K only; the real device has a different GPU path and may differ). Asset system: any (Vita3K on Apple Silicon / MoltenVK)
- Finding: A heavy chapter (here ~166 k triangles over ~200 draws, with one ~63 k-vertex combined mesh) rendered as exploding geometry in Vita3K, yet every mesh drew correctly when drawn alone, and the same pack drew pixel-correct on the Mac GL twin. It reproduced with every rendering approach (VBO + index buffer, VBO + client indices, full client arrays) and was unchanged by raising every sceGxm / vitaGL buffer (legacy pool, RAM/CDRAM pools, VDM / vertex / fragment ring buffers, parameter buffer). So it is not a data bug and not an obvious buffer limit: it reads as a Vita3K/Metal limit at scene complexity. Lighter scenes (an earlier port's ~100 k-triangle rooms) render fine, so there is an effective ceiling.
- Evidence: Vita3K (Mac host); the Mac GL render of the same pack is correct; each mesh isolated is correct.
- Limits: emulator-side; the fix on the content side is fewer triangles a frame (mesh decimation / LODs / culling), which a heavy port needs for the device anyway.

### ANY-161 -- vitaGL in Vita3K: 32-bit indices into one big shared buffer draw spikes
- Status: EXPERIMENTAL (Vita3K only; not checked on a real Vita). Asset system: any (vitaGL)
- Finding: a map drawn with GL_UNSIGNED_INT indices from one large vertex buffer, using per-draw attribute offsets, drew long spikes and missing geometry in Vita3K while the same code was right on the Mac. 16-bit indices, chunks of at most 65,535 vertices, and one vertex + one index buffer per chunk starting at offset 0 drew it right. Both changes went in together, so which one mattered is not known.
- Evidence: Vita3K window captures before / after; the Mac frame stayed pixel-identical across the change.
- Limits: may be a Vita3K-only problem.

### ANY-162 -- vitaGL in Vita3K: raw RGBA8 texture uploads show other textures' contents
- Status: EXPERIMENTAL (Vita3K only). Asset system: any (vitaGL)
- Finding: textures uploaded with glTexImage2D as RGBA8 showed other textures' images (or rainbow noise on compressed textures next to them) in Vita3K; making every colour texture DXT1 / DXT5 cleared most of it. Some textures still show noise in Vita3K, and which ones moves when the memory layout changes.
- Evidence: Vita3K window captures (A/B per change).
- Limits: probably Vita3K's emulation of vitaGL's texture path (vitaGL's texture utilities use the GXM transfer unit and DMA); a real Vita decides.

### ANY-163 -- Ruled out for that Vita3K texture noise (one run each)
- Status: FAILED (as fixes; EXPERIMENTAL as a list). Asset system: any (vitaGL)
- Finding: none of these changed it: our own DXT decoder (matches the Mac's native one within +-4), keeping every upload source alive, Vita3K's texture cache off, glFinish after each upload, a 256-byte-aligned upload source, square-only textures, turning off the blended decal passes, uploading full mip chains with filters set before the upload, Vita3K's High accuracy GPU setting.
- Evidence: Vita3K window captures.
- Limits: Vita3K only.

### ANY-164 -- vitaGL in Vita3K: a second shader program broke the first program's geometry
- Status: OBSERVED (Vita3K, unresolved). Asset system: any (vitaGL)
- Finding: after adding a second shader program (props) next to the world program, the world drew broken geometry in Vita3K while the second program's draws were right; the Mac was right. Not caused by the sky pass or by a GLSL helper function (both tested), and Vita3K's High accuracy setting does not change it.
- Evidence: Vita3K window captures.
- Limits: open; the proposed next step is a tiny probe app testing one GL feature at a time.

### ANY-165 -- glReadPixels returns black in Vita3K: capture the window instead
- Status: EXPERIMENTAL (Vita3K). Asset system: any (vitaGL in Vita3K)
- Finding: an in-app glReadPixels shot is all black in Vita3K (not even the clear colour): Vita3K renders on the host GPU and does not copy frames back into guest memory. Capture the Vita3K window from the Mac instead (CGWindowListCopyWindowInfo with .optionAll, because the window may be on another Space; pick the window whose title holds the title ID; take three captures a few seconds apart and keep the largest, because macOS sometimes catches it mid-animation as a thumbnail). Keep the in-app read-back for the real Vita.
- Evidence: Vita3K.
- Limits: needs screen-recording permission for screencapture.

### ANY-166 -- Vita3K portable copy per port: no shared card, no waiting
- Status: EXPERIMENTAL (Vita3K). Asset system: any
- Finding: Vita3K's `-r <TITLE_ID>` check runs against the default config's card BEFORE `-c` is read, so a second card needs a second Vita3K. A copy of the .app with a `portable/` folder next to it uses portable/ for config, card, cache and logs. A fresh portable copy sat in the GUI forever until `cache/app_compat_db.xml` was copied in from the main install. Install by unzipping the VPK's contents into ux0/app/<TID>; run with -c <cfg> -l 2 -r <TID> and SDL_AUDIO_DRIVER=dummy plus audio-volume 0.
- Evidence: Vita3K (macOS build).
- Limits: macOS paths; the shader compiler module on the card must be the owner's own copy.

### ANY-167 -- Keep a Mac twin of the Vita viewer for pixel-identical regression checks
- Status: VERIFIED (reproducible on the Mac). Asset system: any
- Finding: one C viewer builds for the Mac (SDL2 + GL 2.1, GLSL 1.20) and the Vita (vitaGL, GLSL ES 1.00 through its translator). The Mac build has a --shot mode (fixed camera, N frames, PNG); comparing shots before / after a refactor (e.g. index format, buffer layout, filter order) proves "no visual change" in seconds without Vita3K or the device.
- Evidence: Mac: several refactors verified identical this way.
- Limits: says nothing about Vita-side GL behaviour.

### ANY-168 -- Binary scans for names: allow camelCase after the first underscore
- Status: VERIFIED (Mac). Asset system: any
- Finding: a lower-case-only name filter (`[a-z][a-z0-9_]+`) silently dropped about a fifth of console variables (names like `subsystem_someSetting`). Accept capitals after the first character when the name has an underscore.
- Evidence: Mac; convar objects mapped went up by ~20 %, defaults by ~30 %.

### ANY-169 -- Anti-tamper SDK markers can sit in shipped DLLs without the DLL being protected
- Status: OBSERVED. Asset system: any (commercial anti-tamper SDKs)
- Finding: marker strings and "trigger" branches from an anti-tamper SDK can remain in game DLLs (in movement code, with punishment branches such as speed cuts after some minutes when a check fails) while the DLL itself is plain: standard sections only, normal code entropy, ordinary function prologues. Check that before deciding anything is "protected"; tell the owner either way; a rebuild simply leaves those branches out and never studies how the check decides.
- Evidence: Mac; section table + entropy + prologue bytes, read-only.

### ANY-170 -- Unattended real-game launches can be stopped by the store app's cloud-save conflict dialog
- Status: FAILED (the run) / VERIFIED (the gotcha). Asset system: any game launched through a store / publisher app
- Finding: a reference session sat for over an hour on a "cloud sync failed: keep local or cloud save" dialog (either choice overwrites the other save, so only the owner may pick). Under Wine the dialog can't be clicked by tools. Ask the owner to be at the machine for the first launch after a session that wrote saves.
- Evidence: Mac (CrossOver); window capture of the dialog; session stopped cleanly after an hour, audio setting restored.

### ANY-171 -- Cross-machine determinism: the platform math libraries differ in the last bits; check with full-precision logs
- Status: VERIFIED (Mac and Vita3K; not yet on a device). Asset system: any port with its own simulation layer
- Finding: a fixed-step player sim built with clang for the Mac (arm64) and with the Vita toolchain looked identical in 4-decimal logs, but sinf / cosf / powf from the two C libraries differ in the last bits; the gap stayed hidden until a borderline decision (a ledge-climb start) went the other way on one machine, 16 s into the run. With our own sin / cos / exp / log / pow written in plain float operations, `-ffp-contract=off` in every build, and logs that round-trip floats (`%.9g`), the run is bit-identical. Replays driven one tick per frame from an input file can then be diffed line by line between machines.
- Evidence: Mac vs Vita3K, 1,250 ticks at full precision, 0 differences (before the fix: first difference at tick 981).
- Limits: sqrtf is safe (IEEE-exact hardware op); string-to-float parsing of settings was the same here but is a candidate too.

### ANY-172 -- Quality presets: keep the device-safe "low" as the default, add "high" for the emulator and desktop
- Status: VERIFIED (Mac, Vita3K; not on a device). Asset system: any port with an asset converter and a viewer / runtime settings file
- Finding: the owner wants the port as close to the PC look as possible and treats device tuning as a later step. A converter flag (low / high / ultra texture caps, high reading the full-size streamed levels) plus a small runtime settings file (`quality low|high`, single values to override: draw distance, LOD bias, MSAA) lets one build serve both: low stays the default and must keep working; high is for Vita3K and the Mac; later device tuning edits a text file instead of rebuilding.
- Evidence: both kits run in Vita3K with no failures; the sim logs are identical at both qualities (rendering settings never touch the fixed-step sim).

### ANY-173 -- Vita3K: a big level draws garbled when its props are drawn; the world alone draws right (OPEN)
- Status: FAILED / OPEN (device run pending). Asset system: vitaGL in Vita3K (high accuracy)
- Finding: a large map (hundreds of thousands of triangles per frame, a hundred-odd prop draws) shows spikes and smeared surfaces over the whole frame once props are drawn; with props off the world draws right. No GL error after the uploads; a 4x larger GXM parameter buffer changes nothing. Same family as earlier Vita3K-only artefacts (noisy textures, drawing breaking under load) that every isolated test passed. Also: look at the window capture on every emulator run, not just FPS and FAIL lines (this was missed for several runs).
- Evidence: A/B window captures (props on / off); not reproduced on the Mac.

### ANY-174 -- A synthetic test range for a character controller: exact expectations from the game's own settings
- Status: VERIFIED (Mac, Vita3K). Asset system: any port with a rebuilt player-movement sim
- Finding: hunting for test spots on a real map is slow and the expectations are fuzzy. A generated collision pack with lanes (steps just under / over the step height, ramps just under / over the walkable slope, a wall, ledges up to out of reach, a low ceiling) plus input routes gives exact checks: speeds equal the settings, the step / slope / ledge limits flip exactly where the rules say, jump heights match the decoded per-tick integration (not the continuous formula). Every tick also checks "never inside the world", "no move farther than the speed allows", finite numbers; every run twice for determinism. All routes chained into one input file replay on the device build in the emulator for a cross-machine bit compare.
- Evidence: 25 cases / 116 checks; the chained replay identical Mac vs Vita3K over 6,312 ticks.

### ANY-175 -- "Remove the input along the velocity" leaves rounding that normalises to a full direction
- Status: VERIFIED in the sim; EXPERIMENTAL against the real game (reference runs pending). Asset system: Source-lineage movement (any code that projects a vector off another, then normalises)
- Finding: projecting the wish vector off the velocity (e.g. "a slide can't be pushed forward") when both are parallel leaves a residue of a few ulps; normalising it with a tiny epsilon floor gives a full unit vector whose sign flips tick to tick, and any later "is the input against the motion?" test flips with it (here: an extra stopping deceleration on about a quarter of a straight slide's ticks). If the original game has the same step, match its exact operation order (the residue's sign then matches too) and let reference runs say whether the quirk is real; if not faithful work, clamp tiny lengths to zero.
- Evidence: per-tick slide speeds alternating between two decoded-rule values; the decompiled order reproduces it.

### ANY-176 -- Vita3K on the Mac: a frame referencing more than ~21 MB of vertex data draws scrambled (vertex ring wraps)
- Status: VERIFIED (Vita3K on Mac). Asset system: any vitaGL / GXM app in Vita3K on macOS (MoltenVK)
- Finding: under MoltenVK Vita3K turns memory mapping off and copies each draw's vertex data -- (highest index + 1) x stride from the stream base -- into a fixed ring (64 MiB in the Mac build here, upstream 128) that wraps without waiting for the GPU. With about three frames in flight, ~21 MB per frame is the practical limit; above it earlier draws read later data: spikes, smeared surfaces, huge wrong triangles. Count the bytes your draws reference per frame (not triangles, not draws) and keep under it for Vita3K checks; big shared vertex buffers make it worse (every draw counts its whole range from the base). This likely explains the "spikes" / "world breaks under load" entries in other ports too. A real Vita reads buffers in place.
- Evidence: per-frame byte counts in the viewer; A/B in Vita3K: 24-27 MB scrambled, 20-21 MB clean at 60 fps; the Vita3K source (renderer vulkan creation.cpp ring sizes, objects.cpp RingBuffer::allocate wraps at capacity; renderer.cpp disables mapping on __APPLE__); the run log "memory mapping method: Disabled". Ruled out: GXM parameter buffer size, GL errors, texture cache. glFinish each frame did not fix it.

