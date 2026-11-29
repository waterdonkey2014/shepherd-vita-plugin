# Unity (Mono and IL2CPP, 4.x to 2021.3)

Imported 2026-11-28 from the maintainers' notes across 14 ports, game-neutral, lightly edited. Statuses say where a result was seen
(real Vita / Vita3K / Mac / reading files); nothing since 2026-11-25 ran on a real Vita (the test unit was offline). Entries may
overlap; prefer the numbered VH / GT / TR / FA / EX / BN entries in `vita-knowledge` where both exist.

### UNI-001 -- Dropping an area's compiled code when the player leaves it (JIT eviction) halves the JIT block's high water
- Status: VERIFIED (eviction); EXPERIMENTAL (the one-way-exit handoff). Asset system: Unity (Mono) with a JIT in a fixed executable block; any JIT
- Finding: With a fixed 2 MiB executable block, evicting the compiled traces of an area when the player leaves it (and recompiling on demand) kept the block at about half its high water. An exact-replay check (the same code run interpreted and compiled side by side) found no stale-code mismatches. A "one-way exit" table (exits the player cannot walk back through) is a good place to hand off.
- Evidence: a maintainers' port (details kept private)
- Limits: Needs a correct "area" signal; inside one scene, only exits the player can't walk back through are safe without thrash.

### UNI-002 -- End-of-run reports built as big strings at the memory cap lose the whole report
- Status: VERIFIED. Asset system: Unity (Mono) / any managed runtime
- Finding: A session that ends near the GC heap's cap can run out of memory in its own end-of-run diagnostics (big string builders), losing the last profiler segment and the census. Stream end reports or pre-reserve their buffers at start.
- Evidence: a maintainers' port (details kept private)
- Limits: --

### UNI-003 -- "Zero heap-cap refusals" is not a fit; read the largest free block
- Status: VERIFIED. Asset system: Unity (Mono SGen) / any arena allocator
- Finding: A walk can pass with zero refusals while the arena's largest free block is a few hundred KiB, and meet the cap on the next run. Judge fit by the end's largest free block and gap, and the arena-failure lines, not the refusal count.
- Evidence: a maintainers' port (details kept private)
- Limits: --

### UNI-004 -- A UI screen opened mid-gameplay can be the memory peak; measure each menu at the heaviest place
- Status: VERIFIED. Asset system: Unity (uGUI + TextMeshPro)
- Finding: Opening a settings screen during combat took the GC heap from ~171 MiB to its 184 MiB cap within 40 frames; an inventory screen added ~12 MiB in the same place. Menus that fit from the title screen may not fit in gameplay. Census each menu at the heaviest place; grey what does not fit until it does.
- Evidence: a maintainers' port (details kept private)
- Limits: Numbers are one game's; the method is general.

### UNI-005 -- uGUI: let canvas renderers keep the mesh's channel arrays instead of cloning them
- Status: EXPERIMENTAL. Asset system: Unity (uGUI) reimplementations
- Finding: Passing the mesh's vertex-channel arrays to the canvas renderer instead of copying each channel cut allocation by a net ~0.4-1.8 MiB over a run with identical pictures, copying only when a lent array is written later.
- Evidence: a maintainers' port (details kept private)
- Limits: Copy-on-write must catch every later write.

### UNI-006 -- A Unity sprite from a late-binding SpriteAtlas has no texture until the atlas is requested
- Status: VERIFIED. Asset system: Unity
- Finding: A sprite packed in a late-binding SpriteAtlas is stored with only its atlas tag. Without `SpriteAtlasManager.atlasRequested` / `Register`, it has no texture and uGUI draws a solid box of its colour. Census every drawn Image whose sprite has no texture.
- Evidence: a maintainers' port (details kept private)
- Limits: Unity 2017.1+ (SpriteAtlas).

### UNI-007 -- Engine helpers called from AOT code may run the engine's struct operators in the interpreter
- Status: VERIFIED. Asset system: Unity (Mono, mixed AOT + interpreter)
- Finding: Code compiled AOT that calls UnityEngine struct operators (vector/colour math) can end up running them interpreted: each call is an AOT -> interpreter round trip. Write the IEEE operations on the fields in the IL's own order instead (exact, and native).
- Evidence: a maintainers' port (details kept private)
- Limits: Only where the operator's assembly is interpreted.

### UNI-008 -- Conservative stack scanning keeps dead arrays alive; a referrer walk finds them, a type census cannot
- Status: OBSERVED. Asset system: Unity (Mono SGen) / any conservative-stack GC
- Finding: A large dead array kept alive by a stale stack slot looks like a "heap layout" problem. A type census can't name an owner; a referrer walk can.
- Evidence: a maintainers' port (details kept private)
- Limits: --

### UNI-009 -- A diagnostic that runs at the end on the host's thread may not call into the runtime
- Status: OBSERVED. Asset system: Unity (Mono) hosts
- Finding: A pass verdict for a route must cover the end's own work: an end-of-run diagnostic on the host's (non-runtime) thread that asks the runtime for anything can hang or fault after the "pass".
- Evidence: a maintainers' port (details kept private)
- Limits: --

### UNI-010 -- Time the calls into interpreted game code before pre-building around them
- Status: OBSERVED. Asset system: Unity (Mono)
- Finding: Nested timers on the few hooks where boot calls into game code named the real cost in one VLX pair: parsing the asset catalog's JSON was ~75 % of one call. Measure the call tree first; pre-build what it names.
- Evidence: a maintainers' port (details kept private)
- Limits: --

### UNI-011 -- Managed code in a cached video-memory pool frees main memory, but the video decoder then drew black
- Status: OBSERVED (the black clip: once). Asset system: Unity (Mono)
- Finding: Putting the runtime's IL in a 4 MiB cached CDRAM pool gave ~+4 MiB of spare main memory at the same places with the same frame times (+0.2 s boot), but in that arm a hardware-decoded cutscene drew black. Cause not found; kept as an optional arm.
- Evidence: a maintainers' port (details kept private)
- Limits: Video memory is shared with the decoder's needs.

### UNI-012 -- Time-sliced content generation makes content depend on CPU speed
- Status: EXPERIMENTAL. Asset system: Unity (Mono) game code, any
- Finding: Game code that builds content in a coroutine and yields whenever a Stopwatch passes a millisecond produces a different frame-by-frame result on a slower CPU. For deterministic test routes, pin the stopwatch or replay the yields; expect the device's layout timing to differ from the Mac's.
- Evidence: a maintainers' port (details kept private)
- Limits: Only code that slices by wall time.

### UNI-013 -- Awake / OnEnable must follow Unity's whole activation order
- Status: EXPERIMENTAL. Asset system: Unity reimplementations
- Finding: Calling Awake / OnEnable in a different order than Unity's player changed a fight's outcome stream. Unity breaks ties one way inside a prefab's activation and the other way at a scene load; match both, checked against a real Unity player built from a test project.
- Evidence: a maintainers' port (details kept private)
- Limits: The scene-load tie rule is not built yet.

### UNI-014 -- 1. IL2CPP global-metadata v31: the layout that reads
- Status: OBSERVED (one build). Asset system: Unity (IL2CPP)
- Finding: Unity 2021.3 writes global-metadata **version 31**: a 256-byte header (magic, version, then 31 offset/size pairs); type definitions are 88 bytes; method definitions are 36 bytes (v31 adds a return-parameter token, so v29-30 are 32 bytes); fields and parameters are 12 bytes; images are 40 bytes. The v31 section list differs from v24's (it ends attributeData, attributeDataRange, the unresolved-virtual-call parameter types and ranges, the Windows Runtime names and strings, exportedTypeDefinitions), so a v24 reader misreads it. A reader can check itself: every section size must divide exactly by its record size, and image ranges must stay inside the type table.
- Evidence: reading files. One 2021.3.42f1 build: every section divided exactly, and the types resolved 100 % (finding 2). This build's metadata was not encrypted (magic FAB11BAF at offset 0).
- Limits: v29 and v30 were not seen, only reasoned from the v31 layout. Some games encrypt or obfuscate the metadata; this one did not.

### UNI-015 -- 2. IL2CPP 2021.x type tables: two changes that break a 2019-era reader
- Status: OBSERVED (one build). Asset system: Unity (IL2CPP)
- Finding: In the 2021.x runtime (metadata v31): - `Il2CppGenericClass` holds a pointer to an `Il2CppType` instead of a type-definition index (in our reader from v27 up). - The `byref` flag in the `Il2CppType` bitfield moved from bit 30 to bit 29.
- Evidence: reading files. Before the fix, generic types showed as `?<...>`; after it, the game's fields and signatures resolved 100 %.
- Limits: only v31 was checked. Where between v27 and v31 each change landed was not tested here.

### UNI-016 -- 3. Sizing IL2CPP methods from .pdata alone over-sizes leaf functions, up to 20x
- Status: OBSERVED. Asset system: Unity (IL2CPP), Windows x86-64 builds
- Finding: Leaf functions often have no `.pdata` (unwind) entry. If you size each method up to the next `.pdata` start, a run of tiny leaf methods all get the size of the whole gap. The fix: add every method pointer from every code-gen module's method-pointer table to the list of function starts before sizing, and count shared (folded) addresses once.
- Evidence: reading files. A math-heavy Unity package measured 19.3 MB before the fix and 0.95 MB after it.
- Limits: Windows PE builds only. Mach-O and ELF builds size their functions differently.

### UNI-017 -- 4. MSVC folds identical functions: calls show up under unrelated names
- Status: OBSERVED (two builds, two chats). Asset system: Unity (IL2CPP), Windows builds
- Finding: About a fifth of method rows share an address with another method, because the linker keeps one copy of identical bodies. One-line setters and getters are the usual case. When you read the disassembly back, a call labelled `A.set_x` may really be `B.set_y`. Read the callee's field offset, not its label. Any count built from call targets is an upper bound.
- Evidence: a maintainers' port (details kept private)
- Limits: none known for MSVC builds. Other toolchains fold differently.

### UNI-018 -- 5. Sizing an IL2CPP code rebuild before starting
- Status: THEORETICAL (the ratio is measured on one game; the effort per byte is not measured yet). Asset system: Unity (IL2CPP)
- Finding: Split the game images' methods by namespace and name into four parts: - hand-written game code; - compiler-generated code (lambdas, iterators, async), which comes back with its parent method; - debug and dev menus, which are dropped; - store packages vendored as source, which belong with their libraries.
- Evidence: reading files. Gate 0 of two IL2CPP games, compared on the same scale.
- Limits: a different compiler or optimisation level changes the ratio.

### UNI-019 -- 6. Store packages shipped as source compile into the game's own assemblies
- Status: OBSERVED. Asset system: Unity (Mono and IL2CPP)
- Finding: The add-ons of input, lip-sync and path libraries (UI, glyphs, demos, samples) are often shipped as `.cs` source. They then end up inside `Assembly-CSharp` or the game's own assemblies. Count them as library code, not game code, or the rebuild estimate grows by double digits.
- Evidence: reading files. About 0.56 MB of a 4.43 MB set of "game" images was vendored library source.
- Limits: none.

### UNI-020 -- 7. Store and Unity libraries in an IL2CPP game often exist as IL in another Mono game
- Status: OBSERVED. Asset system: Unity (IL2CPP), with Mono games as the IL source
- Finding: Match an IL2CPP image's methods against an IL assembly of the same library from another game. A match needs the same type full name, method name, parameter count and parameter names. Strip the numbers from compiler-generated names before comparing. If the match is high, that library comes back as IL instead of being rebuilt by hand. - 90-100 % matched: common JSON, tweening, pathfinding, math, Burst, TextMeshPro, uGUI, Addressables and Timeline builds, even across Unity 2021.3 and 2022.3. - About 79 %: URP across versions. - About 53 %: a major input library across versions; its internals are obfuscated, so name matching undercounts.
- Evidence: reading files. 13 libraries matched against three Mono games' IL.
- Limits: version gaps lower the match. Obfuscated libraries need a check on the API surface (finding 8) instead.

### UNI-021 -- 8. Measure the API surface a game uses before rebuilding or shimming a library
- Status: OBSERVED. Asset system: Unity (IL2CPP)
- Finding: Scan the game images for direct `call rel32` / `jmp rel32` edges into each library image. That gives the exact set of library methods the game calls. Shims and version swaps only need that surface, not the whole library. With folded functions (finding 4) it is an upper bound.
- Evidence: reading files. For one input library, the game called a few hundred methods directly, and about 60 % of them exist in an older Mono build of the same library. Most of the rest were folded one-liners or obfuscated internals.
- Limits: virtual, interface and delegate calls are not seen.

### UNI-022 -- 9. What a Unity 2021.3 3D game calls that Shepherd lacks, by area
- Status: OBSERVED (floors). Asset system: Unity (IL2CPP; the same engine API as Mono)
- Finding: The icall key strings of Unity 2021.3 are identical to the 2022.3 ones, so Shepherd's keys match by name.
- Evidence: reading files. `reach.py` walks direct calls from the game images (then with every library image added) and finds the icall name strings; `icall_match.py` compares the result against Shepherd's `[Icall("...")]` keys as of 2026-11-27.
- Limits: the counts are one game's. A 2D game or a game without terrain reaches a different set. "In Shepherd" means a key exists, which may be a stub.

### UNI-023 -- 10. Burst jobs ship twice in an IL2CPP build
- Status: OBSERVED (one build). Asset system: Unity (IL2CPP + Burst)
- Finding: Each Burst job is compiled twice: - into `lib_burst_generated.dll`, with one native copy per CPU variant (here two, ~38 KB each); - as its C# fallback inside `GameAssembly`.
- Evidence: reading files. 19 jobs; every one had its managed `Execute` in GameAssembly.
- Limits: not checked whether stripping can drop the managed fallback in other builds.

### UNI-024 -- 11. Shepherd has no 3D physics; PhysX 4.1 is the engine to add
- Status: THEORETICAL. Asset system: Unity 2019.3 and later, which use PhysX 4.1 (Mono or IL2CPP; check the version)
- Finding: For a Unity 3D game, PhysX 4.1 is the right physics engine: - It is the physics engine inside Unity 2021.3 itself, so the same solver, the same fixed step and the same joint-break rules keep vehicle feel and destruction as the game shipped them, as long as the game's code comes back exactly. - Unity's Rigidbody, Collider, Joint, Physics.*Cast / Overlap* and WheelCollider calls map almost 1:1 onto it. WheelCollider is PhysX's own vehicle code. - It is open source (BSD-3), supports sleeping and islands, can dispatch work to a second core, and builds for 32-bit ARM.
- Evidence: reading files (the project settings, and the physics icalls in finding 9). Nothing has been built for the Vita yet.
- Limits: Unity before 2019.3 used PhysX 3.x, which is a different version to match.

### UNI-025 -- 12. Two kinds of vehicle code in Unity games: C# raycast wheels vs WheelCollider
- Status: OBSERVED. Asset system: Unity (any)
- Finding: Store vehicle packages come in two kinds: - Some write their own wheels in C# (ray or sphere casts plus their own tyre model). They need only Rigidbody and the scene queries from the engine, and their feel comes back with the code. - Others sit on Unity's WheelCollider. They need PhysX's vehicle code underneath.
- Evidence: reading files. In one game, the player car used C# wheels and the traffic cars used WheelColliders.
- Limits: none.

### UNI-026 -- 13. Building destruction is usually pre-fractured, and a fracture library in the build may be editor-only
- Status: OBSERVED. Asset system: Unity (any)
- Finding: Large destruction tends to ship as pre-cut chunks held by joints with a break force. Each building shows one baked combined mesh until the player enters its activation bounds; only then do the chunks and joints go live.
- Evidence: reading files (component counts per scene).
- Limits: games that fracture at run time (Voronoi at impact) need the fracture code itself.

### UNI-027 -- 14. Port vs code-faithful demake: rebuild the code, cut the world, and how to tell
- Status: THEORETICAL. Asset system: any (written for Unity IL2CPP)
- Finding: A game can keep its own code exact (rules, missions, story, vehicle feel) while its world is cut down at repack time. We call that a **code-faithful demake**. It sits between a port (code and data as shipped) and a remake (a new engine reading the game's data).
- Evidence: a maintainers' port (details kept private)
- Limits: the per-object RAM cost of an engine record plus a managed object has not been measured yet. The estimate rests on object counts, not bytes.

### UNI-028 -- 16. Unity 2021.3 players without type trees: borrow 2022.3 trees, drop the fields Unity added, and judge by exact byte size
- Status: OBSERVED. Asset system: Unity 2021.3 (serialized format 22)
- Finding: Player builds of Unity 2021.3 carry no type trees. Stack tree sources in this order: 1. the game's own Addressables / localization bundles, which often keep trees for a few classes; 2. a 2022.3 game's bundle trees, minus the fields Unity added in 2022; 3. a second 2022.3 game's trees for whatever is still missing.
- Evidence: reading files with Shepherd.Assets: 80 % of non-script objects read byte-exact with 0 mismatches. That covers GameObject, Transform, Mesh, Texture2D, Material, AudioClip, Light, Animator, Rigidbody, the colliders, HingeJoint and more. Still to do: FixedJoint, CharacterJoint, ConfigurableJoint, ParticleSystem, Camera, Canvas, Terrain, VFX Graph and shaders. Shader parameter arrays misread under the 2022.3 tree.
- Limits: the exact Mesh field is not confirmed. It must be checked against a mesh-heavy file.

### UNI-029 -- 17. ELIAS adaptive music is plain JSON plus Vorbis stems
- Status: OBSERVED (format) / THEORETICAL (the player). Asset system: any (ELIAS middleware; seen in Unity)
- Finding: ELIAS project data (`.mepro`) is plain JSON: themes, BPM, time signatures, tracks with intensity levels and variations, transition presets and buses. The audio is ordinary Vorbis stems. A small own player can do bar-synced layer switching from the JSON, so no ELIAS code is needed. To spare the Vita's CPU, pre-mix each theme's stems per intensity level at repack time, so at most two Vorbis streams play at once (current plus crossfade).
- Evidence: reading files (the JSON and the stem headers). No player is built yet.
- Limits: games driving many live ELIAS parameters may need more than pre-mixed levels.

### UNI-030 -- 18. Unity 2021.3 videos can be VP8 WebM: convert to H.264 at repack time
- Status: OBSERVED (format) / THEORETICAL (conversion). Asset system: Unity (any)
- Finding: VideoClips in 2021.3 players can be VP8 in WebM, up to 1440p60. The Vita decodes H.264 in hardware, so re-encode them at repack time (`ffmpeg`, 960x544) and play them through Shepherd's AVC path.
- Evidence: reading files (VideoClip headers). Nothing is converted yet.
- Limits: none known.

### UNI-031 -- 20. Reading IL2CPP machine code back by hand: what is slow
- Status: OBSERVED (three methods). Asset system: Unity (IL2CPP), x86-64
- Finding: Name-annotated disassembly reads at about **10 instructions per C# line** for gameplay code: calls, field reads/writes, switches. To annotate, map call targets to method names and `[this+off]` to field names. Methods made mostly of inlined vector math (vertex loops, noise) are the slowest to read back. When the hand set is large, a decompiler is worth asking for (it was not tried here; ask before downloading one).
- Evidence: reading files. Three spot checks, between 163 and 680 instructions each.
- Limits: the effort is not timed yet. That happens in the code kits.

### UNI-032 -- K1-1. 2022.3 -> 2021.3 layout trims, more fields
- Status: OBSERVED. Asset system: Unity 2021.3 (format 22, no type trees)
- Finding: Besides the collider / rigidbody / texture / mesh fields from the census, Unity 2022 added `JointDrive.useAcceleration` (every drive in ConfigurableJoint) and, for terrain, `DetailDatabase.m_DetailScatterMode` plus five `DetailPrototype` fields (`density`, `useDensityScaling`, `alignToGround`, `positionJitter`, `targetCoverage`). Dropping them makes 2022.3 trees read 2021.3 ConfigurableJoint and TerrainData byte-exact.
- Evidence: reading files; exact-size check over a whole build, 0 mismatches, negative control (every layout shifted 4 bytes) 0 exact.
- Limits: terrain trees are big; several equal-size drop sets fit one object (see K1-3), the chosen set is the 2022.2 feature's.

### UNI-033 -- K1-2. FixedJoint and CharacterJoint layouts composed from other joints
- Status: OBSERVED (one 2021.3 build). Asset system: Unity 2019.3+ (PhysX joints)
- Finding: When no bundle in reach carries a FixedJoint or CharacterJoint tree, compose them from proven HingeJoint / ConfigurableJoint pieces. FixedJoint = m_GameObject, m_ConnectedBody, m_ConnectedArticulationBody, m_BreakForce, m_BreakTorque, m_EnableCollision, m_EnablePreprocessing (aligned), m_MassScale, m_ConnectedMassScale (no anchors). CharacterJoint = the hinge's head (GameObject, bodies, m_Anchor, m_Axis, m_AutoConfigureConnectedAnchor, m_ConnectedAnchor), m_SwingAxis (Vector3f), m_TwistLimitSpring, m_LowTwistLimit, m_HighTwistLimit, m_SwingLimitSpring, m_Swing1Limit, m_Swing2Limit (SoftJointLimitSpring / SoftJointLimit), m_EnableProjection (bool, aligned), m_ProjectionDistance, m_ProjectionAngle, then the hinge's tail (break force / torque, collision, preprocessing, mass scales).
- Evidence: reading files; hundreds of thousands of joint objects read byte-exact, negative control 0.
- Limits: older Unity versions lack m_ConnectedArticulationBody (2020.1+).

### UNI-034 -- K1-4. A gradient for the trimming search: the reader's failure position
- Status: OBSERVED. Asset system: Unity (tree reading)
- Finding: When every trial layout throws, use the position where the reader failed (Shepherd.Assets reports the field and "@pos") as the score: |object size - failure position| + a constant. The search then moves toward the right drop instead of wandering.
- Evidence: reading files; TerrainData and ConfigurableJoint, which threw on every trial before.
- Limits: a misread array size can fail early for unrelated reasons.

### UNI-035 -- K1-5. Pre-fractured destruction is stored as live chunks; batch at pack time
- Status: OBSERVED. Asset system: Unity (any)
- Finding: A pre-fractured building may be stored in the scene as its chunks, each with an enabled renderer, rigidbody and joints; the "baked combined mesh" is set up by the game's script at run time. A converter that only reads the scene must draw the chunks (at rest they are the building) and merge them itself: baking static renderers to world space and merging per (material, 64 m cell) up to 65,535 vertices took tens of thousands of renderers down to about two thousand draws.
- Evidence: reading files + Mac render.
- Limits: chunk renderers multiply vertex counts (every chunk has its own faces): the merge cuts draws, not triangles.

### UNI-036 -- K1-6. Unity terrain under a town: without it, water shows through the streets
- Status: EXPERIMENTAL. Asset system: Unity (any)
- Finding: Streets and lawns can be a Unity terrain rather than meshes; a converter that skips TerrainData shows the water plane or the void between the kerbs. A workable first draw: heights at ~1 m, ~8 m tiles each with its dominant layer's texture, vertex tint from the other layers' average colours (for DXT layers, the mean of each block's two end-point colours is close enough).
- Evidence: Mac renders before / after.
- Limits: no splat blending, holes or detail grass; the real blend is shader work.

### UNI-037 -- K1-10. Picking a material's colour texture in URP and custom shaders
- Status: OBSERVED. Asset system: Unity URP
- Finding: `_BaseMap`, `_MainTex`, `_BaseColorMap` first; then any texture property whose name says albedo / base colour / diffuse; then any texture that is not a utility map (normal, bump, mask, occlusion, metallic, emission, detail, height, noise, specular, parallax, flow, dissolve, distortion, foam). Without the utility exclusions a custom water shader's distortion map was drawn as the water's colour.
- Evidence: Mac renders.
- Limits: shaders that colour from a gradient / profile texture still need their own handling.

### UNI-038 -- Engine fit: Unity 4.5 calls that Shepherd lacks, by area (the table asked for)
- Status: EXPERIMENTAL (static count). Asset system: Unity 4.x (Mono)
- Finding: Unity 4.5 has one monolithic `UnityEngine.dll`. Walking from every Unity member a game calls, through that DLL's own managed code, to the internal calls (icalls) it reaches, then matching by normalised name against Shepherd's implemented keys and Unity 2021's icall manifest: about **33 %** of the reach is already in Shepherd, **40 %** is in Unity 2021 but not in Shepherd, and **27 %** exists only in 4.x. Even the matches need a 4.5 binding table (4.5 says `INTERNAL_get_position`, 2021 says `get_position_Injected`: same behaviour, different names and argument shapes). By area:
- Evidence: reading files on the Mac (IL metadata walk, nothing run). "Reachable" is a static over-estimate. The icall counts are engine API names, not game content.
- Limits: one game's reach. Another 4.x game reaches a different set, but the areas are the usual 4.x gaps.

### UNI-039 -- A Unity 4.x player file (format 9) in one paragraph
- Status: EXPERIMENTAL. Asset system: Unity 4.x
- Finding: Serialized-file format 9: a 20-byte BIG-endian header (metadata size, file size, format, data offset, endianness byte), then LITTLE-endian metadata: version string, platform, type-tree count (0 in player builds: no field descriptions at all), a big-id flag, the object table (20 bytes a row: i32 path id, u32 start, u32 size, i32 type id, u16 class id, u16 destroyed) and the external file list. PPtrs are 8 bytes (i32 file, i32 path id). `mainData` holds the project-wide managers AND the first scene; `levelN` hold the others. A scene loads its whole own `sharedassetsN.assets`; that file's PreloadData lists only what it needs from OTHER files (so a per-scene dependency set = its own objects + the preload list, not the preload list alone).
- Evidence: reading files; every file of one build opens; a per-scene count built from the preload list alone came out with 0 meshes.
- Limits: 4.x player builds. Asset bundles and editor builds carry type trees.

### UNI-040 -- No type trees: prove every hand layout by the object's byte size, with a negative control
- Status: EXPERIMENTAL (reading files; VERIFIED as a check, the layouts are 4.5.0f6's). Asset system: Unity (any version without type trees)
- Finding: Each object's byte size is a free exact check: a layout is right only if it ends on the object's last byte, for EVERY object of that class in the build. The negative control (every layout shifted by one 4-byte field) must then fail on every object, which proves the check can see a wrong layout. With this, 41 built-in classes were written by hand for 4.5 and all proven in one afternoon, including Mesh (plain + compressed), Texture2D, Material, Shader, AnimationClip and every common scene component.
- Evidence: Mac, reading a whole player build: 100 % of objects of the 41 classes end exactly; 0 % pass shifted.
- Limits: a variable-length field can in theory hide a wrong guess on one object; requiring every object of the class makes that vanishingly unlikely. The same idea is in the 5.3 port's report.

### UNI-041 -- Unity 4.5 layouts that differ from what you would guess (each found by the byte-size check)
- Status: EXPERIMENTAL. Asset system: Unity 4.5
- Finding:  - **Objects end unaligned** when their last field is a bool (GameObject, MonoScript, Animator): no trailing align is written. - **Camera:** one i32 after the target texture, then the HDR / occlusion bools (aligned), then two stereo floats; nothing after. - **PhysicsManager:** the raycasts-hit-triggers bool (aligned) comes BEFORE the layer collision matrix. - **ScriptMapper:** a map from shader PPtr to name (the PPtr first). - **AudioClip, streamed:** where the bytes would be there is one u32 offset into `<file>.resS` instead (tell them apart by whether what is left equals the aligned size). - **Mesh 4.5:** blend-shape data (40-byte vertices, 12-byte shapes, channels, weights), bind poses, bone-name hashes, root bone hash, then four bytes of flags (compression, stream compression, readable, keep vertices) + keep-indices, aligned, the index buffer, the skin, VertexData (channels 4 B, streams 12 B: mask, offset, stride u8, divider u8, frequency u16), then the compressed mesh, which in 4.x still has a bind-pose vector and packs colours as one int vector (4 x 8 bits). - **AnimationClip:** even a LEGACY clip serializes the full Mecanim muscle clip (4.x transforms are 48 bytes: float4 position, quaternion, float4 scale), then the generic bindings (u16 class id + two flag bytes, aligned), the PPtr curve mapping and events. - **A script's bool field is aligned to 4** in MonoBehaviour data.
- Evidence: Mac, reading files; each was a parse miss until changed, then every object ended exactly.
- Limits: 4.5.0f6. Other 4.x minors may differ (the 4.3 / 4.5 additions: sorting layers, stereo, update mode). Re-check with the exact-end test.

### UNI-042 -- Unity 4.x Windows builds ship shaders as ARB assembly + D3D9 asm (almost no GLSL)
- Status: THEORETICAL (the translator is a later kit). Asset system: Unity 4.x
- Finding: A 4.x shader object holds ShaderLab text with every compiled program inline: opengl programs are mostly ARB assembly (`!!ARBvp1.0` / `!!ARBfp1.0`), only a few GLSL, no GLES, plus d3d9 / d3d11 / d3d11_9x. Nothing can be fed to the Vita's compiler as is. Plan: translate ARB / D3D9 asm -> Cg automatically at repack time (exact math, keyword variants named in each block) and hand-write the screen-space effects. The ARB text is easy to read for checking a material's math (e.g. which UV set a texture uses).
- Evidence: reading files.
- Limits: 5.3 moved programs into an LZ4 blob with no GL programs on Windows (the 5.3 port's report).

### UNI-043 -- Reading render state from ShaderLab text: the first pass only
- Status: EXPERIMENTAL. Asset system: Unity (any version with ShaderLab text)
- Finding: A compiled surface shader has a ForwardBase pass and a ForwardAdd pass; the second carries `Blend One One` and `ZWrite Off`. A reader that scans the whole SubShader for Blend / ZWrite makes every opaque surface additive and see-through. Take queue tags from the SubShader, and Blend / ZWrite / Cull / AlphaTest from the first Pass block only.
- Evidence: Mac: the first render showed the inside of a solid object through its walls; fixed by the first-pass rule.
- Limits: only until real shader translation replaces the text scan.

### UNI-044 -- Unity meshes through a GL view with z flipped: front faces stay clockwise
- Status: EXPERIMENTAL. Asset system: Unity (any), drawn with OpenGL / vitaGL
- Finding: Keep Unity's world coordinates and flip z in the view matrix (as Unity does for GL). Front faces are then still clockwise on screen: `glFrontFace(GL_CW)` + cull back. Counter-clockwise shows floors from underneath.
- Evidence: Mac, both settings rendered and compared.
- Limits: a mirrored transform (negative scale) flips it per object.

### UNI-045 -- Unity 4 DXT textures: a size cap is a byte offset, and rows are already GL order
- Status: EXPERIMENTAL (Vita3K run in progress; not on a real Vita). Asset system: Unity 4.x (likely 5.x too)
- Finding: Most PC textures are DXT1 / DXT5 with a full mip chain stored largest first. Capping at 512 or 1024 means skipping the top levels by their byte sizes (blocks x 8 or 16) and keeping the rest: no decode, no re-encode, no quality loss below the cap. Unity stores rows bottom-up, which is OpenGL's order: upload as is, UVs as is. Only DXT textures WITHOUT mips need a decode + filter.
- Evidence: Mac: a whole scene's textures capped and drawn correctly; GXM samples DXT1 / DXT5 natively.
- Limits: textures with no mip chain above the cap.

### UNI-046 -- Some Unity 4 games bake light into their own material slot, not Unity's lightmaps
- Status: EXPERIMENTAL. Asset system: Unity 4.x
- Finding: Check LightmapSettings before planning lighting: it can be empty everywhere while the materials carry a custom lightmap texture slot sampled with the SECOND UV set. The look is then mostly baked (good for the Vita), and a first unlit preview is just base x colour x that texture (the albedo term of the shader, read from its ARB fragment program).
- Evidence: reading files + Mac render.
- Limits: a studio choice, not a Unity default.

### UNI-047 -- PC Unity games can carry the mobile touch path: answer the touch DLL, keep the platform
- Status: THEORETICAL. Asset system: Unity 4.x (Mono)
- Finding: A PC build of a game that started on iPad may keep its touch gesture code and feed it on Windows through a tiny native touch DLL (init / count / get point, P/Invoke). On the Vita, answer those three calls from the front touch panel: the game's own gesture code runs untouched, and `Application.platform` stays a desktop player (changing the platform switches far more than input).
- Evidence: reading files (decompile, not shared).
- Limits: the 5.3 port found the same DLL shipped but unused: there it is a GetTouch binding instead.

### UNI-048 -- Unity 4 Mono code fits .NET 8; watch XmlSerializer saves and Steam Cloud saves
- Status: THEORETICAL. Asset system: Unity 4.x (Mono)
- Finding: Every BCL member one 4.x game and its middleware call exists on .NET 8 (the only "missing" ones are the runtime's multi-dimensional array accessors). The reference to mscorlib 2.0.5.0 must be remapped. Two things to plan for: XmlSerializer (Reflection.Emit unless the runtime falls back to reflection mode) and saves written through Steamworks' remote storage instead of files (the Vita needs a file-backed stand-in).
- Evidence: reading files (census over IL metadata).
- Limits: one game.

### UNI-049 -- Memory for a 3D Unity 4 game at 960x544: video memory is the tight one
- Status: THEORETICAL (to be measured on the device). Asset system: Unity 4.x, 3D
- Finding: For a 3D game first made for 512 MB tablets, main RAM fits easily; video memory does not at a 1024 texture cap for the bigger scenes, and does at 512 with room (textures can also spill to main RAM). Plan with the tablet-class target, not the PC.
- Evidence: estimate from reading files (texture bytes at each cap, mips included).
- Limits: estimate only.

### UNI-050 -- Unity 4.x "opengl" shader programs translate mechanically to GLSL ES 1.00 (exact math, every variant)
- Status: EXPERIMENTAL (Mac; the Vita compile runs in Vita3K next, on the device at its first device kit). Asset system: Unity 4.x (any game whose Windows/Mac build ships ARB programs)
- Finding: Translate ARB_vertex_program / ARB_fragment_program one instruction per GLSL statement, keeping ARB's rules: RSQ and LG2 take |x|, scalar ops replicate, write masks assign only their components, _SAT clamps, KIL discards if ANY component is negative, CMP per component (not mix(), which turns 0*inf into NaN), PARAM {x} = (x,0,0,1). The constant bank c[] becomes one uniform vec4 array filled per draw from a binding table (state.matrix.mvp / modelview rows, the program's own Matrix / Vector / Float header bindings); literals inline unless ARL indexes the bank. The vertex/fragment pair is linked by matching the texcoord varyings. About 22 opcodes cover a whole game's programs.
- Evidence: Mac, a whole build: 715 program pairs (every pass, every keyword variant), 0 translation failures; 1,430/1,430 files pass glslangValidator as GLSL ES 1.00; 715/715 compile + link on the Mac GL 2.1 driver (GLSL 1.20 after the #version swap).
- Limits: ARB only (the build's GLSL programs and D3D-only programs need other paths); fog OPTIONs and SHADOW2D need care.

### UNI-051 -- Unity 4 forward lighting, reproduced outside Unity (what the base / add passes expect)
- Status: EXPERIMENTAL; the vertex-light and SH-light brightness factors are still being calibrated against the real game. Asset system: Unity 4.x (forward rendering)
- Finding: Per object, by layer: the brightest directional light that is not "Not Important" feeds ForwardBase (_WorldSpaceLightPos0 w=0, _LightColor0 = colour x intensity; the shaders double it); "Important" lights always get one additive ForwardAdd pass each; "Auto" lights fill up to QualitySettings' pixel light count; up to 4 leftover point/spot lights go to the VERTEXLIGHT_ON variant (unity_4LightPos{X,Y,Z}0, unity_4LightAtten0 = 25/range^2, unity_LightColor0..3); the rest and the ambient go into SH in ShadeSH9's layout (SHA = (L1, L0), SHB, SHC). _World2Object is the inverse WITHOUT the uniform scale (the shaders multiply by unity_Scale.w). The pixel light count comes from the game's own QualitySettings level.
- Evidence: Mac: a lit scene with every material on its translated shaders, base + additive passes.
- Limits: shadows off (SHADOWS_OFF variants); cookies not handled.

### UNI-052 -- Unity 4.5 MonoBehaviour data without type trees: rebuild every layout from the IL, prove it by byte size
- Status: EXPERIMENTAL (reading files; VERIFIED as a check for this Unity version). Asset system: Unity 4.x (Mono)
- Finding: A player build's script data can be read exactly with layouts rebuilt from the game's assemblies (System.Reflection.Metadata, no Unity needed). Rules that held over a whole game: fields base-class first in declaration order; written if not static / const / readonly / [NonSerialized] and public or [SerializeField]; bool / byte / char / short are followed by an align to 4; strings and arrays align after their data; enums are 4-byte ints; any UnityEngine.Object subclass (the game's own MonoBehaviours too) is an 8-byte PPtr; T[] and List<T> are vectors (no nested collections); custom [Serializable] classes inline; Vector2/3/4, Color, Rect as floats; AnimationCurve (keys + pre/post infinity) and GUIStyle written natively. Prove it like the built-in classes: every object must end on its last byte; a 4-byte shift must fail them all; and turn each rule off in turn to see which ones the game actually exercises.
- Evidence: Mac, a whole build: 5,007 of 5,007 MonoBehaviours exact (184 classes, every scene); negative control 0 of 4,337; alignment off -> 2,816 fail, [SerializeField] ignored -> 1,152 fail, nesting depth 1 -> 150 fail.
- Limits: not exercised by this game, so unproven here: readonly fields, enums smaller than int, custom structs, nesting > 3, Quaternion / Matrix4x4 / Bounds / Color32 / LayerMask / Gradient / RectOffset, short / long / double fields.

### UNI-053 -- Engine code must not use Unity's `==` on Unity objects
- Status: VERIFIED (Mac). Asset system: Unity (any version whose Object equality goes through the engine), any reimplementation
- Finding: `obj == null` on a UnityEngine.Object runs Unity's own operator, which asks the engine whether the object is alive. Inside the engine, an object whose wrapper is not bound yet (e.g. the GameObject passed to the create call from its own constructor) reads as "null", and the engine then makes a second object. Use `is null` / `ReferenceEquals` for Unity objects in engine code.
- Evidence: Mac: every `new GameObject(...)` produced an orphan until the check changed; then 0 exceptions on the path.
- Limits: none known.

### UNI-054 -- Unity 4.x code runs on .NET 8 by remapping Mono's 2.0.5.0 BCL references
- Status: VERIFIED (Mac, CoreCLR); EXPERIMENTAL for Mono 8 on the device. Asset system: Unity 4.x (Mono ".NET 2.0 subset"), CoreCLR / Mono 8
- Finding: rewrite each assembly's references to mscorlib / System / System.Core / System.Xml 2.0.5.0 (Unity's key) to version 4.0.0.0 with .NET's key; .NET's facades forward every type, and nothing else needs changing. The BCL DLLs that ship with the game are not loaded.
- Evidence: Mac: 9 game assemblies load and run 1,800 frames (menu -> scene) with no BCL-related fault.
- Limits: the code's BCL calls were checked to exist on .NET 8 beforehand (census).

### UNI-055 -- Shader.name in a player is the ShaderLab name, not m_Name
- Status: VERIFIED (Mac). Asset system: Unity 4.x player files
- Finding: a Shader's m_Name is a file-safe copy ("A - B" for "A/B"); Unity's Shader.name returns the name inside the ShaderLab text. Middleware that finds shaders by name (NGUI) fails with m_Name.
- Evidence: Mac: NGUI's "no clipped shader" error gone once Shader.name returned the ShaderLab name.
- Limits: Unity 4.5 seen; later versions not checked.

### UNI-056 -- A MonoScript's assembly name can be a full assembly name
- Status: VERIFIED (Mac). Asset system: Unity 4.x
- Finding: m_AssemblyName is usually "X.dll" but can be "X, Version=0.0.0.0, Culture=neutral, PublicKeyToken=null"; take the part before the first comma (a file-name helper cuts it at the version's dot instead).
- Evidence: Mac: one scene's visual-scripting master component resolved after the change.
- Limits: none known.

### UNI-057 -- Unity's built-in resources ship next to a player build
- Status: VERIFIED (Mac). Asset system: Unity 4.x players (likely later too)
- Finding: PPtrs to "library/unity default resources" resolve to `<Data>/Resources/unity default resources` (plus `unity_builtin_extra`), format 9, no type trees. Built-in shaders live there (e.g. "GUI/Text Shader", the font material's shader); without it, middleware that swaps shaders by name (NGUI: "GUI/Text Shader" -> "Unlit/Text") makes no draw call.
- Evidence: Mac: the menu's labels appeared once the reader opened that folder.
- Limits: Unity 4.5 seen.

### UNI-058 -- Unity 4 dynamic-font glyph convention
- Status: VERIFIED (Mac). Asset system: Unity 4.x dynamic fonts (NGUI 3.x text)
- Finding: `CharacterInfo.vert = (left bearing, top above the baseline, width, -height)`; `uv` = the glyph's rectangle on the font page with the bottom row at yMin; `width` = the advance. NGUI's baseline comes from ')' with these, so text sits right only with this convention. Glyphs from the font's own TrueType data (inline in the Font object) with FreeType.
- Evidence: Mac: the menu's labels in the game's font, placed as in the game.
- Limits: style flags by FreeType synthesis (bold / oblique), not Unity's.

### UNI-059 -- A 2D camera's near plane can be negative
- Status: VERIFIED (Mac). Asset system: any (Unity UI cameras)
- Finding: a UI camera with near -2 puts its widgets at depth 0; "behind the camera" tests must compare with the near plane, not 0.
- Evidence: Mac: no button was touchable until the test changed.
- Limits: none.

### UNI-060 -- Camera.eventMask defaults to every layer (it is not serialized)
- Status: VERIFIED (Mac). Asset system: Unity 4.x (any engine answering Unity's camera properties)
- Finding: eventMask is not in the Camera's serialized data; Unity's default is all layers (-1). A property fallback that answers 0 for unset values breaks every touch raycast the game masks with it.
- Evidence: Mac: the game's touch rays went from mask 0 to hits once the default was -1.
- Limits: Unity 4.5 seen.

### UNI-061 -- Legacy Animation sampling: keep the last frame of a clip that ends
- Status: EXPERIMENTAL (looks against the real game not compared yet). Asset system: Unity legacy Animation (4.x)
- Finding: sample each playing state at its wrapped time (Loop / PingPong / clamp) with Hermite curves per component (quaternions normalized), layers highest first taking weight, and when a non-looping state passes its end, sample it at its length BEFORE stopping it -- objects keep the final pose (doors stay open). "Play automatically" starts the default clip on activation.
- Evidence: a maintainers' port (details kept private)
- Limits: compressed rotation curves and PPtr curves are not applied (logged when met).

### UNI-062 -- Scripted touch on 3D puzzles: rotations follow the pointer's angle around the part
- Status: VERIFIED (Mac). Asset system: any touch-puzzle game (here Unity 4, legacy touch code)
- Finding: a turn (key, dial) is the angle of the pointer around the part's centre on screen, so a straight drag saturates near 180 degrees; script an arc around the part instead, and start the touch ON the part (else it is never grabbed). Solve checks often run only after release and want the part within a tolerance of its target (read the target from the part's fields first).
- Evidence: Mac: lid to 0.007 deg of its target, key to its 180-degree stop, both solved by the game's own checks.
- Limits: drag-to-angle ratios are per part; measured, not computed.

### UNI-063 -- Unity 4 image-effect chain, driven from outside Unity
- Status: VERIFIED (Mac + Vita3K menu); looks against the real game not compared yet. Asset system: Unity 4.x (OnRenderImage / Graphics.Blit / RenderTexture.GetTemporary), any reimplementation
- Finding: cameras that render into textures go first, then the rest by depth. A camera whose GameObject has enabled scripts with OnRenderImage(src, dst) draws into a pooled temporary (with depth); the scripts run in COMPONENT order, each dst a new temporary, the last one's dst = the camera's own target (null = the screen). Blit(src, dst, mat, pass) = RenderTexture.active = dst, mat._MainTex = src (Unity really changes the material), Unity's quad (0,0)-(1,1) at z 0.1 under GL.LoadOrtho (glOrtho 0,1,0,1,-1,100), pass -1 = every pass in order. Blit(src, mat, pass) without dst draws into whatever is active. Camera.Render() is synchronous (inventories render item pictures with it from Update).
- Evidence: a maintainers' port (details kept private)
- Limits: Unity 4.5; full-screen cameras only (viewport-rect cameras with effects not handled); ImageEffectOpaque not handled.

### UNI-064 -- _ProjectionParams / _ZBufferParams stay the camera's during its blits
- Status: VERIFIED (Mac). Asset system: Unity 4.x image effects (depth-reading ones: DOF, fog, SSAO)
- Finding: Blit loads an ortho matrix, but the built-ins the effect shaders use to linearise depth (_ZBufferParams, _ProjectionParams) must keep the CAMERA's near / far. Deriving them from the current projection (the blit's ortho) breaks every depth effect.
- Evidence: Mac: DOF focus correct only after the split (blit matrices vs camera parameters).

### UNI-065 -- _CameraDepthTexture from the effects' own target (no second pass)
- Status: VERIFIED (Mac); does NOT carry to vitaGL (FAILED entry below). Asset system: Unity 4.x forward, desktop GL
- Finding: when a camera's effects set depthTextureMode |= Depth, attach a depth TEXTURE to the temporary the camera renders into and publish it as the global _CameraDepthTexture before the chain runs -- the effects read raw depth exactly as from Unity's own pass.
- Evidence: Mac: DOF on a zoom focuses on the zoomed object, background soft.
- Limits: transparent objects that write depth end up in it (Unity's pass is opaque-only).

### UNI-066 -- Material.passCount must be the shader's real pass count
- Status: VERIFIED (Mac). Asset system: Unity 4.x Standard Assets image effects
- Finding: SSAOEffect.Start disables itself unless its material has exactly 5 passes; a stub answering 1 turns it off for good. Answer from the shader's first SubShader.
- Evidence: a maintainers' port (details kept private)

### UNI-067 -- An effect enabled during a level load must Start before its first OnRenderImage
- Status: VERIFIED (Mac). Asset system: Unity 4.x player loop reimplementations
- Finding: Unity takes a loaded level in after the frame's rendering, so scripts enabled during the load start before they are ever rendered. An engine that loads at the end of the frame and renders right after calls OnRenderImage first; effects that set their "supported" flag in Start then disable themselves (SSAO ran once and switched off).
- Evidence: Mac: SSAO x1 -> x619 frames once Start runs first.

### UNI-068 -- BlitMultiTap with a fixed-function first SubShader
- Status: EXPERIMENTAL (looks not compared to the real game). Asset system: Unity 4.x (glare / blur packages)
- Finding: the blur material's FIRST SubShader is fixed-function (four SetTexture stages: texture x 0.25 summed), which Unity picks on PC GL; the second (programmable) one expects offsets the script never sets. BlitMultiTap's offsets are in SOURCE TEXELS (one texcoord set per tap). A built-in 4-tap average program reproduces it.
- Evidence: Mac: glare's downsample + blur iterations run; the composite draws.

### UNI-069 -- SSAO without _CameraDepthNormalsTexture
- Status: FAILED (open). Asset system: Unity 4.x SSAOEffect
- Finding: SSAO reads the depth-NORMALS texture (a second scene pass with Unity's depth-normals replacement shader); fed only depth (or nothing) it darkens the whole picture heavily. Off by default until that pass exists.
- Evidence: a maintainers' port (details kept private)

### UNI-070 -- Unity 4.5 ParticleSystem (Shuriken) layout, proven over a whole build
- Status: VERIFIED. Asset system: Unity 4.5 (serialized ParticleSystem, class 198)
- Finding: system fields (length, delay, speed, seed, 4 bools aligned) then 16 modules, each starting with its enabled flag (aligned): initial, shape, emission (type, rate, 4 x u16 burst counts, 4 x float times, u8 count), size, rotation, colour, UV, velocity, force, external forces, clamp, size / rotation / colour by speed, collision, sub-emitters (6 PPtrs). MinMaxCurve = scalar, max curve, min curve, i16 state (aligned); 4.x gradient = 8 packed RGBA32 keys, 8 + 8 u16 times, 2 u8 counts (68 bytes). Two 4.5 specifics a later-Unity memory gets wrong: MinMaxGradient's two constant colours are PACKED RGBA32 (not 4 floats), and the collision module has NO collisionMessages flag (it ends at voxelSize).
- Evidence: a maintainers' port (details kept private)
- Limits: Unity 4.5 (4.x earlier may lack collision quality / voxelSize).

### UNI-071 -- Unity's built-in particle shaders: every variant carries a _OFF keyword
- Status: VERIFIED (Mac). Asset system: Unity 4.x built-in shaders with multi_compile pairs (Particles/*: SOFTPARTICLES_OFF / _ON)
- Finding: a variant picker that rejects any program with keywords outside the active set finds NOTHING for these shaders (all variants carry SOFTPARTICLES_OFF or _ON) and drops the material. Treat an extra "<X>_OFF" keyword as the pair's default (cheapest mismatch) and prefer it.
- Evidence: Mac: particle draws went from "no working shader" (skipped) to drawn.

### UNI-072 -- Fixed-function SetTexture combiners -> GLSL ES, and take the first SubShader that translates
- Status: EXPERIMENTAL (no fixed-function material drawn and compared yet). Asset system: Unity 4.x ShaderLab fixed-function passes (unlit)
- Finding: `combine A * B [+|-|+- C]`, `lerp(A) B, C`, `A op B`, `src alpha`, `one - src`, Double / Quad, a separate alpha part, and `constantColor (..)` / `[prop]` map to a small GLSL ES fragment program (prev starts as the vertex colour; texture per stage with its _ST). Pick the first SubShader whose passes ALL translate (as Unity picks the first the GPU runs): GLSL-only or lit-FF SubShaders fall through to the next.
- Evidence: a maintainers' port (details kept private)
- Limits: Lighting On / Material blocks, texture matrices, BindChannels not translated.

### UNI-073 -- Unity 4.5 MovieTexture -> Vita H.264 at repack time
- Status: VERIFIED (conversion) / THEORETICAL (device playback). Asset system: Unity 4.x MovieTexture (Theora in Ogg, inside the asset)
- Finding: layout = name, loop (aligned), audio clip PPtr, movie bytes (u8 array), colour space -- read exactly; the bytes are a plain Ogg Theora file. ffmpeg -> libx264 960x544 Main@3.1, -bf 0, faststart: 7 clips 1080p 38 MiB -> 8.8 MB, every frame kept. The game draws the texture into any rect, so 960x544 needs no letterbox.
- Evidence: ffprobe on all 7 outputs (Main, level 31, has_b_frames 0, 960x544). Not played on a device yet.

### UNI-074 -- First guess at the 4.5 Shuriken layout (later-Unity fields)
- Status: FAILED (superseded)
- Finding: float colours in MinMaxGradient and a collisionMessages flag: 0 / 69 exact. Fixed by reading the bytes (finding above).
- Evidence: a maintainers' port (details kept private)

### UNI-075 -- A global texture's _ST defaults to (1, 1, 0, 0)
- Status: VERIFIED (Mac). Asset system: Unity 4.x shaders translated with per-property uniform slots
- Finding: effect shaders transform UVs with `<tex>_ST` even for GLOBAL textures (_CameraDepthNormalsTexture_ST). No material holds it; resolving an unknown vector to zero collapses every sample to one texel. Unknown `_ST` -> (1, 1, 0, 0), as Unity does.
- Evidence: Mac: the SSAO program's slot list (`ROOM_SHADE_DUMP`), and the fix.

### UNI-076 -- _CameraDepthNormalsTexture: Unity's own replacement shader from the built-in resources
- Status: VERIFIED (the texture) / SSAO itself still FAILED below. Asset system: Unity 4.x forward (SSAO, edge detection)
- Finding: draw the camera's opaque objects (queue < 2500) again with `Hidden/Camera-DepthNormalTexture` (unity default resources; its first SubShader, RenderType Opaque, translates) into a temporary cleared to (0.5, 0.5, 1, 1), and publish it as a global. Shader.Find must search the built-in resource files as Unity's does. Only do it while an effect that reads it actually runs.
- Evidence: Mac: the texture on screen shows encoded view normals + depth (`ROOM_FX_SHOWDN=1`).

### UNI-077 -- Unity 4 "!!GLSL" programs -> GLSL ES with a slot-array convention
- Status: VERIFIED (compiles + draws on the Mac); EXPERIMENTAL (looks: bokeh wrong, light shafts incomplete); Vita compiler not tried. Asset system: Unity 4.x shaders compiled for OpenGL at target 3.0 (hlsl2glsl output)
- Finding: Unity 4 emits GLSL (not ARB) for target-3.0 shaders: one text with #ifdef VERTEX / #ifdef FRAGMENT, gl_Vertex / gl_MultiTexCoordN / gl_Color / gl_Normal / TANGENT attributes, gl_ModelViewProjectionMatrix / gl_ModelViewMatrix / gl_TextureMatrix[0], named uniforms, gl_FragData[0], texture2DLod. Mechanical mapping: named uniforms -> slots of one vec4 array per stage (#define name arr[k] / .xyz / .x; mat4 = mat4(...) of 4 row slots transposed into columns), samplers -> s<unit>, attributes renamed, the built-in matrices from state slots. Pick the GLSL variant by the MATERIAL's keywords (these shaders have many keyword variants) and re-translate when they change.
- Evidence: a maintainers' port (details kept private)
- Limits: uniform arrays, gl_ProjectionMatrix / gl_NormalMatrix not mapped; MRT (gl_FragData[1]) needs its own path.

### UNI-078 -- Unity 4 immediate drawing for effects (SetPass / DrawMeshNow / GL / OnRenderObject)
- Status: EXPERIMENTAL. Asset system: Unity 4.x reimplementations
- Finding: Material.SetPass stores (material, pass); DrawMeshNow and GL.Begin..End draw at once with it, at GL's current projection / modelview (a camera starts both at its own; push / pop; LoadOrtho = glOrtho(0,1,0,1,-1,100)). OnRenderObject runs on every enabled script after each camera's scene with Camera.current = that camera; restore the camera's target afterwards (scripts leave RenderTexture.active elsewhere).
- Evidence: a maintainers' port (details kept private)

### UNI-079 -- Unity 4.5 passes initialized structs as `out` to some icalls
- Status: VERIFIED (Mac). Asset system: Unity 4.x icall forwarding (any rewriter that boxes args into an array)
- Finding: `Graphics.SetRenderTarget(RenderBuffer, RenderBuffer)` calls `Internal_SetRTBuffer(out colorBuffer, out depthBuffer)` -- the structs are INPUTS passed as out. A forwarder that sends null for every out parameter loses them (both targets fell to the screen). Forward the current value of out structs (locals are zero-initialized; out references can stay null).
- Evidence: Mac: the light shafts' passes went from the screen to their render textures.

### UNI-080 -- Variants use material + global keywords
- Status: VERIFIED (Mac). Asset system: Unity 4.x (Shader.EnableKeyword)
- Finding: scripts (the light shafts) select variants with GLOBAL keywords; translating with the material's keywords only gives the keyword-less variant, which draws nothing useful. Pick with material keywords union global keywords; re-translate when they change.
- Evidence: Mac: shafts went from 0 to light once globals counted.

### UNI-081 -- Render targets mixing render textures (colour of one, depth of another; MRT)
- Status: VERIFIED (Mac); Vita: MRT open. Asset system: Unity 4.x Graphics.SetRenderTarget(RenderBuffer...) on GL / vitaGL
- Finding: RenderBuffers carry their render texture's id; a target = (colour A, optional colour B, depth from C) built and cached as its own framebuffer. The epipolar light shafts write depth-break marks into another texture's depth and test them in a later pass. MRT via glDrawBuffers on desktop GL; vitaGL here takes the first colour only.
- Evidence: Mac: the game's LightShafts draw (lamp beam, window shafts), 0 exceptions.

### UNI-082 -- The Light Shafts asset (epipolar volumetric light) runs outside Unity
- Status: VERIFIED (draws on the Mac); EXPERIMENTAL (looks not compared with the real game). Asset system: Unity 4.x "Light Shafts" (OnRenderObject; shadow-map camera with RenderWithShader; float targets; MRT; ZTest [_ZTest]; global keywords; GLSL target-3.0 shaders)
- Finding: everything above plus: OnRenderObject after the camera's scene with Camera.current set and the camera's depth texture already published; float formats (RGFloat / RFloat / ARGBFloat / RGInt -> RGBA32F on desktop); property-driven ZTest resolved at draw time; RenderWithShader = the camera's opaque objects with the replacement shader into its target.
- Evidence: a maintainers' port (details kept private)

### UNI-083 -- Unity 4.5 legacy particle layouts (EllipsoidParticleEmitter 15, ParticleAnimator 12, ParticleRenderer 26)
- Status: VERIFIED. Asset system: Unity 4.5 serialized files
- Finding: Emitter = GameObject PPtr, enabled, emit (aligned), min/max size, energy, emission, world / local / rnd velocity, emitter velocity scale, tangent velocity, angular + rnd angular velocity, rndRotation / worldspace / oneShot (aligned), ellipsoid, min emitter range. Animator = PPtr, doesAnimateColor (aligned), 5 packed RGBA32 colours, world / local rotation axes, size grow, rnd force, force, damping, stopSimulation, autodestruct -- and the object ENDS on those two bytes (no align). Renderer = the Renderer head + camera velocity scale, stretch mode, length scale, velocity scale, max particle size, UV tiles x / y, cycles.
- Evidence: a maintainers' port (details kept private)

### UNI-084 -- Playing Unity 4 MovieTextures on a desktop engine: decode the converted file, not the Theora
- Status: VERIFIED (Mac). Asset system: Unity 4.x MovieTexture (game code drives Play / OnGUI DrawTexture)
- Finding: decode the repack-time H.264 (the device's AVC input) with ffmpeg as raw RGBA (vflip for GL) into the movie's texture, frame-locked to the game clock; the game's own video manager works unchanged. One file serves the Mac test and the Vita.
- Evidence: Mac: a 10 s zoetrope clip, 100 / 100 frames through the game's iOSVideoManager.

### UNI-085 -- Unity 4.5 LineRenderer layout (120)
- Status: VERIFIED (layout); EXPERIMENTAL (drawing: not yet seen in the game's moment)
- Finding: the Renderer head, positions (vector<Vector3>), start width, end width, start colour, end colour (packed RGBA32), use world space -- the object ends on that flag (no align). Draw as a camera-facing strip; the script API is SetVertexCount / SetPosition / SetWidth / SetColors / useWorldSpace (all INTERNAL_CALL_ icalls in 4.5).
- Evidence: a maintainers' port (details kept private)

### UNI-086 -- Unity 4.5 SkinnedMeshRenderer layout + the mesh's bone weights
- Status: VERIFIED (layouts); EXPERIMENTAL (looks: not yet seen in their moment; run-time draws carry no scene lights yet)
- Finding: SkinnedMeshRenderer = the Renderer head, quality (int), updateWhenOffscreen (bool, aligned), mesh PPtr, bones (vector<PPtr<Transform>>), blend-shape weights (vector<float>), root bone PPtr, local AABB, dirty-AABB flag (aligned). The Mesh's m_Skin = per vertex 4 float weights + 4 int bone indices (32 B), bind poses row-major. CPU skinning: bone.localToWorld x bindpose, weighted sum, draw at identity.
- Evidence: a maintainers' port (details kept private)

### UNI-087 -- Unity 4 forward shadows outside Unity: depth map + screen mask + the game's SHADOWS_SCREEN variants
- Status: VERIFIED (Mac); EXPERIMENTAL (one cascade; Vita cost unmeasured). Asset system: Unity 4.x forward rendering (directional light shadows)
- Finding: translate each ForwardBase pass's SHADOWS_SCREEN variant (+ VERTEXLIGHT_ON) alongside the SHADOWS_OFF one; per camera render a light-space depth map (orthographic) and the camera's depth with Unity's Hidden/Camera-DepthTexture as a replacement shader; a small collector (depth -> world -> light clip -> PCF, lerp by shadow strength) writes the screen mask the variants sample as _ShadowMapTexture. Pick the shadow light among those whose culling mask overlaps the camera's (a game can have shadow-casting lights for a separate inventory layer that would otherwise win as "brightest").
- Evidence: a maintainers' port (details kept private)

### UNI-088 -- Translated materials list every sampler: an unset material entry must not hide a global texture (SSAO read white)
- Status: VERIFIED (Mac). Asset system: Unity 4.x image effects reimplemented (any engine that bakes "every sampler a shader reads" into the material)
- Finding: a converter that lists each sampler as a material texture ("unset = white default") silently hides Shader.SetGlobalTexture / camera-published textures (_CameraDepthNormalsTexture, _CameraDepthTexture). Unity's rule: a global fills any sampler the material leaves unset. Symptom: SSAO's occlusion a flat ~0.5 everywhere (one white texel = one depth 100 m + one normal for every sample). Fast diagnosis that worked: a hand-edited translation that paints the pass's own inputs in screen bands (depth | normal.z | normal.y): three flat bands = the input is a constant texture.
- Evidence: a maintainers' port (details kept private)

### UNI-089 -- GLSL programs with vertex texture fetch: bind the vertex stage's samplers too (bokeh washed the screen white)
- Status: VERIFIED (Mac); Vita (vertex texture fetch on vitaGL) untested. Asset system: Unity 4.x "!!GLSL" (target 3.0) shaders bridged to GLSL ES, e.g. DepthOfField34's Bokeh34 sprites
- Finding: Bokeh34 reads each sprite's colour and size in the VERTEX shader (texture2DLod at texcoord1); a bridge that writes sampler bindings from the fragment stage only leaves that sampler on unit 0 -> every sprite reads a stray texture at full size -> white wash. List both stages' samplers (and add them to the material's sampler set).
- Evidence: a maintainers' port (details kept private)

### UNI-090 -- Unity 5.3 serialized files are format 15, with no type trees, and only the object-table row differs from 2017+
- Status: EXPERIMENTAL for the format facts (parsed on the Mac). THEORETICAL for the reader patch (not written yet).. Asset system: Unity (Mono), 5.3 (likely 5.0-5.4; not checked)
- Finding: A Unity 5.3 player build writes serialized-file format 15 without type trees. The header, type table, 64-bit path ids, 12-byte PPtrs, script table and externals already match what a format-17+ reader handles. The one difference is the object-table row: format 15 has `i64 pathID, u32 start, u32 size, i32 typeID, u16 classID, i16 scriptIndex, u8 stripped` where 17+ has a type index. With a patch to that row (about 20 lines), the missing type trees can come in as fallback trees: built-in classes by class id, and MonoBehaviours by the 16-byte per-script type hash that every format-15 file stores.
- Evidence: reading files on the Mac. Every file in one game is format 15 with no type trees, including both builtin-resource files. Layouts fed this way parse 8 classes to the exact object end (see the next two findings).
- Limits: Unity 5.3.4 only; 5.0-5.2 and 5.4-5.6 were not checked. An editor build or an asset bundle can carry type trees, which removes the need for hand-written layouts.

### UNI-091 -- Unity 5.x keeps bulk data in side files, and a scene's assets are spread across files
- Status: EXPERIMENTAL. Asset system: Unity 5.x
- Finding: Texture2D pixels usually live in `.resS` files: `m_StreamData` holds an offset and size into the side file, and the object itself holds no pixels. AudioClip data lives in `.resource` files, which are FMOD FSB5 banks (in Unity 5, `m_Resource` points into them). A scene's real asset set is its own `sharedassetsN` file plus whatever its PreloadData pulls from earlier files. Budget per scene from that union, not from the scene's own file.
- Evidence: reading files on the Mac. Nearly all textures in one game pointed into `.resS`, and all audio sat in `.resource` FSB5 banks.
- Limits: textures marked readable, or very small ones, may keep their pixels inline. Unity 4 keeps everything inline and uses no FSB5.

### UNI-092 -- Unity 5.3 player layouts that differ from what you would guess (each one cost a parse run)
- Status: EXPERIMENTAL. Asset system: Unity 5.3
- Finding: In a 5.3 player build: - **Light** has no `m_AreaSize`, because that field is editor-only. After the type come colour, intensity, range, spot angle, cookie size, then a shadow block of six fields, and the object ends at `m_BounceIntensity`. The real order is: PPtr, enabled + align, type, colour (16 bytes), intensity, range, spot angle, cookie size, then shadow type, resolution, strength, bias, normal bias, near plane, then cookie PPtr, halo + align, flare PPtr, render mode, culling mask, lightmapping, bounce intensity. - **MonoScript** ends with a bool that is not padded to 4 bytes. - **MeshRenderer** has a 12-byte tail after the Renderer base: 5.3's `m_AdditionalVertexStreams` PPtr.
- Evidence: Mac, using the exact-end check. The guessed layouts missed every Light by 8 bytes and every MonoScript by 3 bytes. The fixed layouts had 0 misses.
- Limits: 5.3 only. Field order changes between minor versions, so re-check with the exact-end test.

### UNI-093 -- Test hand-written layouts by exact object end, with a wrong-version layout as the negative control
- Status: EXPERIMENTAL. Asset system: Unity (any version without type trees)
- Finding: Parse every object of a class and require the reader to land exactly on the object's recorded size. Any leftover or overrun bytes count as a miss, and the miss size points to the missing field: 8 bytes is two floats or a PPtr tail, 3 bytes is a missing or extra align. Then run the previous version's layout on the same files. It should fail on every object; if it doesn't, the test is too weak to tell the versions apart.
- Evidence: Mac. With 5.3 layouts, 8 classes ended exactly. With the 4.5 Texture2D layout on 5.3 files, every texture failed.
- Limits: it proves only that the sizes add up. Two same-sized fields swapped still pass, so check one known value per class.

### UNI-094 -- Unity 5.3 shaders keep their programs in an LZ4 blob; Windows builds have bytecode only
- Status: EXPERIMENTAL. Asset system: Unity 5.3
- Finding: In 5.3 the shader's text holds only `GpuProgramIndex N`. The programs sit in one LZ4-compressed blob per shader. Each entry has a version int (201509030), the program type, 3 stats ints, a keyword list (so every variant names its keywords), then the code. A Windows player ships d3d9 (SM2 + SM3), d3d11 and d3d11_9x programs, with no GL programs and no text, so nothing can be translated from GLSL.
- Evidence: reading files on the Mac. Every shader's blob decoded with our own LZ4 block decoder.
- Limits: Mac or Linux builds of the same game would carry GL programs. 5.4+ may change the entry header.

### UNI-095 -- D3D9 shader bytecode keeps its CTAB constant table, so the names survive
- Status: EXPERIMENTAL (CTAB present). THEORETICAL (the front end is not written).. Asset system: Unity 5.x (and anything that ships D3D9 SM2/SM3 bytecode)
- Finding: Every d3d9 program in Unity's blob carries the CTAB constant table, which holds the names, registers and sizes of the constants and samplers. So a small D3D9 bytecode disassembler can feed a D3D9-assembly-to-Cg translator, and the results still bind by name. The D3D9 token format is public and short. A shader that has only DX11 programs (for example a tessellated water shader) uses Unity's own fallback sub-shader, and the port can do the same.
- Evidence: reading files. CTAB was present in every d3d9 program checked in Unity's Standard shader.
- Limits: d3d11-only builds have no CTAB (they use DXBC reflection chunks instead), and nothing here covers them.

### UNI-096 -- FSB5 Vorbis setup headers can be regenerated exactly with stock libvorbis
- Status: EXPERIMENTAL. Asset system: Unity 5+ (FMOD FSB5 banks), and FMOD games in general
- Finding: FSB5 Vorbis streams leave out the Vorbis setup header (the codebooks) and name it by a CRC32 instead. FMOD made those headers with libvorbis at fixed settings, so you can rebuild them: 1. Call `vorbis_encode_init_vbr(channels, rate, quality)` and `vorbis_analysis_headerout`. 2. Sweep quality from -0.10 to 1.00 in 0.01 steps. 3. Keep each setup packet whose zlib CRC32 matches the bank's CRC.
- Evidence: Mac (Homebrew libvorbis 1.3.x). Every setup CRC one game uses matched (a handful of channel/rate pairs, mono and stereo, 44.1 and 48 kHz).
- Limits: depends on the encoder build FMOD used. A bank made with a differently tuned libvorbis, or outside that quality range, will not match; the tool prints "no match" for it. The packet-to-Ogg rebuild itself is not written yet.

### UNI-097 -- Unity 5's Standard shader has a cheap SM2 path below LOD 200, and mobile-era games often ship their own low tier
- Status: THEORETICAL (not run on a Vita; the speed go / no-go is the first device kit).. Asset system: Unity 5.x
- Finding: Unity 5's Standard (and Standard Specular) shader has two sub-shaders: SM3 at LOD 300 and SM2 at LOD 150. With `Shader.globalMaximumLOD` at 200 or lower, Standard uses its cheap SM2 BRDF path with no normal maps, the path that ran on 2013-era iPads. Games that started on mobile often keep their device-tier tables and a PC graphics menu (shader LOD, shadows, SSAO, DOF, bloom) inside the PC build. Set the Vita default through the game's own lowest tier rather than inventing a quality ladder, and keep the higher tiers as A/B options.
- Evidence: reading files and the decompiled game code (Mac).
- Limits: it helps only if most materials are Standard or have their own LOD-200 sub-shaders. A game's custom shaders without low-LOD sub-shaders get no benefit.

### UNI-098 -- Unity 5 PC builds in linear colour space need a plan for sRGB on GXM
- Status: THEORETICAL. Asset system: Unity 5.x+ (linear colour space)
- Finding: A Unity 5 game in linear colour space marks its colour textures sRGB and renders lighting in linear space, often through an HDR camera with tonemapping. GXM can linearise on texture fetch (its gamma modes). Two things are unproven: whether that works with DXT, and what the final encode back to gamma costs. The fallback is gamma-space lighting with a colour match against the real game. Check PlayerSettings' colour space at Gate 0; it changes the shader and post plan.
- Evidence: reading files (PlayerSettings, texture flags). Nothing has been run.
- Limits: gamma-space Unity games (all Unity 4, and many 5.x mobile ports) don't have this problem.

### UNI-099 -- Unity 5 games can ship each video twice: re-encode from the mobile mp4
- Status: EXPERIMENTAL. Asset system: Unity 5.x (games that started on mobile)
- Finding: The PC player plays Theora MovieTextures from `resources.assets`, but a game that started on iOS may also ship H.264 + AAC mp4s in `StreamingAssets`. Re-encode from the mp4 rather than the Theora: it is the better source and needs no Theora decoder. Those mp4s use High profile with B-frames, so they still need a re-encode for the Vita's decoder (see GT-002).
- Evidence: reading files (ffprobe metadata only).
- Limits: PC-only games have only the Theora copy.

### UNI-100 -- A native plugin that ships with a game is not proof the game calls it
- Status: EXPERIMENTAL. Asset system: Unity (any), and any engine with native plugins
- Finding: Before planning a shim for a shipped native DLL, find every importer and check that one has a live instance in a scene or prefab. A leftover class can import the DLL and never run. Unity 5+ also has built-in Windows touch (`Input.touchCount` / `Input.GetTouch`), so a 5.x game may read touch through Unity even when a Windows-touch DLL from its 4.x days still ships.
- Evidence: reading files. The DLL is byte-identical to the one in a 4.x game that does use it. In the 5.3 game its only importer has no instance in any scene. Mapping the touch screen then needs one new binding (`GetTouch`) instead of a DLL shim.
- Limits: none known. It's a check, not a rule.

### UNI-101 -- UnityEngine.Networking ships with every 5.3 player; leave it out of the icall census unless the game uses it
- Status: EXPERIMENTAL. Asset system: Unity 5.1-2018 (UNET era)
- Finding: Every Unity 5.x player ships UNET's `UnityEngine.Networking.dll` whether or not the game uses it. If an icall census walks all middleware, UNET adds dozens of network icalls nobody calls. Seed the walk only from assemblies the game's code actually references.
- Evidence: Mac. The first census run counted UNET; the game references none of it.
- Limits: networked games do use it.

### UNI-102 -- Engine fit: Unity 5.3 calls that Shepherd lacks, by area (the table asked for)
- Status: EXPERIMENTAL (static count). Asset system: Unity 5.3 (Mono)
- Finding: Unity 5.3 still has one monolithic `UnityEngine.dll`. The census walks from every Unity member the game and its middleware call to the icalls those members reach, then matches by normalised name against Shepherd's implemented keys and against Unity 2021's icall manifest. For one mid-size 3D puzzle game, the reach split three ways: - **39 %** already in Shepherd; - **38 %** in Unity 2021 but not in Shepherd (Shepherd's code can be extended); - **23 %** only in 5.3 (removed or renamed by 2021: new bindings needed).
- Evidence: Mac (the census reads IL metadata only; nothing was run). "Reachable" is a static over-estimate: a call that can be reached is not necessarily run.
- Limits: one game's reach. A different 5.3 game will reach a different set, but the areas (rendering, OnGUI, legacy Animation, AudioSource, WWW) are the usual 4.x/5.x gaps. The counts here are icall names, not game content.

### UNI-103 -- A Unity 5.3 Mono game's BCL use fits .NET 8, and its mscorlib remap matches 4.x
- Status: EXPERIMENTAL. Asset system: Unity 5.3 (Mono)
- Finding: Unity 5.3 games still reference **mscorlib 2.0.5.0**, the same remap as Unity 4.x. In one 5.3 game's BCL use, everything resolved on .NET 8 except three things: - `System.Net.ServicePointManager` (used only for web calls; stub it); - the runtime-provided multi-dimensional array accessors; - BinaryFormatter, used only in a bug reporter that never runs on the Vita.
- Evidence: Mac (Census BCL rows).
- Limits: one game. Games that use BinaryFormatter for saves, or System.Web / Remoting, will differ.

### UNI-104 -- Cutscene and sequencer code that sets members by name needs care under full AOT
- Status: THEORETICAL. Asset system: Unity (Mono -> full AOT on the Vita)
- Finding: Small in-house sequencers (often written in UnityScript) animate values on any component by looking members up by name through reflection. Reflection works under full AOT, but only if nothing strips the members it names. Root the target types and members in the linker config, or turn trimming off for game assemblies.
- Evidence: reading the decompile. Nothing has been run.
- Limits: only applies when a linker or trimmer is on.

### UNI-105 -- ilspycmd on an Apple-silicon Mac fails to start until `DOTNET_ROOT` is set
- Status: EXPERIMENTAL. Asset system: any .NET game (Unity Mono, XNA/FNA)
- Finding: The `ilspycmd` global tool can fail with a hostfxr / x64 runtime error on an arm64 Mac when the SDK is installed per user. Setting `DOTNET_ROOT=$HOME/.dotnet` before running it fixes it.
- Evidence: Mac; one failed run, then it worked.
- Limits: system-wide .NET installs may not hit this.

### UNI-106 -- Write hand layouts as type-tree text, not as hand-written readers
- Status: EXPERIMENTAL. Asset system: Unity (any version without type trees)
- Finding: A small indented text format (`type name`, a trailing `!` for align-after, `T[]` for vectors, named structs that expand) turns into the engine's own TypeTreeNode lists. One generic decoder then serves every class, and the negative control is generated (insert a field) instead of being hand-written. Unity class shapes only, so the file holds no game data and can be shared.
- Evidence: Mac. 28 classes, first run 25 exact; the 3 misses were fixed from the miss sizes alone (+3 = an align that isn't there, -4 = a missing empty vector).
- Limits: Values come back as dictionaries (slower than typed readers); a converter can afford it, a runtime might not.

### UNI-107 -- A negative control with one shift position can pass by chance: use two
- Status: EXPERIMENTAL. Asset system: Unity (any hand-written layout)
- Finding: Shifting a layout by one 4-byte field at the start still fit a handful of objects of one class exactly, because a misread vector count happened to land on the end. Use two shift positions (at the start, and before the last field) and fail the control only if an object fits both. Report each shift's count separately.
- Evidence: Mac. One shift: a few renderer objects of thousands fit. Two shifts: 0 fit both.
- Limits: none known.

### UNI-108 -- Unity 5.3 player layouts: whether a last bool is padded is per class
- Status: EXPERIMENTAL. Asset system: Unity 5.3
- Finding:  - **Camera** ends unaligned after `m_StereoMirrorMode`; it also has `m_TargetEye`. - **LineRenderer** ends unaligned after `m_UseWorldSpace`. - **PreloadData** has a `m_Dependencies` string vector after its assets. - **Shader** and **SkinnedMeshRenderer** end padded after their last bool.
- Evidence: Mac, the exact-end check over a whole build (+3 and -4 misses before the fix, 0 after).
- Limits: 5.3 only.

### UNI-109 -- Unity 5.x mesh vertex streams aren't stored: compute them
- Status: EXPERIMENTAL. Asset system: Unity 5.0-2017
- Finding: 5.x `m_VertexData` stores only channels (stream, offset, format, dimension) and one data blob. - Each stream holds its channels interleaved. Stride = the sum of dimension × format size over the stream's channels. - Streams follow one another, each starting on a 16-byte boundary. - Channel order: position, normal, colour, uv0-uv3, tangent. - Formats: 0 float32, 1 float16, 2 colour bytes, 3 byte.
- Evidence: Mac. A whole scene's meshes decoded and drawn with the right shapes, normals and texture coordinates.
- Limits: 2018+ stores streams differently (and has 32-bit indices); 4.x stores the streams.

### UNI-110 -- 5.x compiled ShaderLab writes tags in capitals
- Status: EXPERIMENTAL. Asset system: Unity 5.x
- Finding: A 5.x shader's stored text has `"LIGHTMODE"="FORWARDBASE"`, not `"LightMode"="ForwardBase"`, so a case-sensitive check finds no lit shaders. Match tags case-insensitively. Unity's Standard shader writes `Blend [_SrcBlend] [_DstBlend]` and `ZWrite [_ZWrite]`: the values are material floats holding `UnityEngine.Rendering.BlendMode` numbers (0 Zero, 1 One, 5 SrcAlpha, 10 OneMinusSrcAlpha, ...).
- Evidence: Mac. "Lit" materials went from 0 to all but two after the fix.
- Limits: none known for 5.x.

### UNI-111 -- Take scene names from the build's own BuildSettings, not a list in the repo
- Status: EXPERIMENTAL. Asset system: Unity (player builds)
- Finding: BuildSettings' first field (in globalgamemanagers) is a vector of scene paths, and scene N is `levelN` + `sharedassetsN.assets`. Reading it at pack time keeps scene names out of git and works for any game.
- Evidence: Mac, 5.3.
- Limits: 5.x+ names it globalgamemanagers; 4.x keeps it in mainData.

### UNI-112 -- A first lit draw can't assume a directional key light
- Status: EXPERIMENTAL. Asset system: Unity (any)
- Finding: A scene can have no directional light on the main camera's layers and a black ambient. It is then lit by point and spot lights per layer, plus light probes, reflection probes and emission. A "one directional light" first draw comes out mostly black. Choose lights per object instead: the lights whose culling mask includes the object's layer, strongest at the object's centre first. Keep a no-light (albedo) arm to check the geometry.
- Evidence: Mac. One light lit about 40 % of a scene's objects; up to 8 per object lit all the visible ones, and the albedo arm showed the whole room in place.
- Limits: per-vertex and without probes, it is still darker than the game.

### UNI-113 -- Fixed-function light that approximates linear-space Unity in gamma
- Status: EXPERIMENTAL. Asset system: Unity (linear colour space) on fixed-function GL / vitaGL
- Finding: For a gamma-space stand-in for linear lighting: - light colour × intensity^(1/2.2) - point falloff 1 / (1 + 5 d²/r²): Unity's 1 / (1 + 25 d²/r²) raised to 1/2.2, fitted - ambient^(1/2.2)
- Evidence: Mac, by eye (no side-by-side with the real game yet).
- Limits: N·L is still not corrected (grazing light stays too dark). A stand-in until real shaders and a linear pipeline.

### UNI-114 -- Script (MonoBehaviour) layouts from IL metadata alone, keyed by each file's per-script type hash
- Status: EXPERIMENTAL. Asset system: Unity (Mono), 5.x without type trees (the method fits 4.x too, with that version's rules)
- Finding: Read every assembly in `Managed/` as metadata (System.Reflection.Metadata; nothing decompiled). Find each MonoBehaviour's class from its MonoScript (assembly, namespace, class). Build the head (`m_GameObject`, `m_Enabled` + align, `m_Script`, `m_Name`) plus the serialized fields by Unity's rules, as engine type trees, and register them by class 114 + the 16-byte type hash the file stores for that script type. A component with a missing script decodes as the head alone.
- Evidence: Mac. Every scripted component of a whole 5.3 build decoded to exactly its byte size, across a few hundred script classes: game code, an NGUI-style UI library, a visual-scripting runtime, UnityScript, Standard Assets effects, uGUI. The type hash never mapped to two different layouts.
- Limits: the rules below are 5.3's; check other versions with the exact-end test. Generic and polymorphic serialization ([SerializeReference]) is 2019+ and not covered.

### UNI-115 -- Unity 5.3's script serialization rules, as the exact-end test settled them
- Status: EXPERIMENTAL. Asset system: Unity 5.3 (Mono)
- Finding:  - **Which fields:** base class first, in declaration order. A field is serialized when it is not static, const, readonly or `[NonSerialized]`, and is public or `[SerializeField]`. - **Which types:** - primitives (C# `char` = UInt16) and string - enums, as int - UnityEngine.Object references, as PPtr - Unity's own structs (Vector2/3/4, Quaternion, Color, Color32, Rect, Matrix4x4, Bounds, LayerMask, AnimationCurve, Gradient, GUIStyle, RectOffset) - `[Serializable]` concrete non-generic classes and structs from the game's or Unity's assemblies (their `[Serializable]` bases count, abstract and generic bases included) - `T[]` and `List<T>` of the above
- Evidence: Mac, the exact-end check over a whole build, plus a check that every object reference read from the script data names an existing object (tens of thousands, 0 bad).
- Limits: 5.3. Enum-as-int and the generic rule change in later versions.

### UNI-116 -- AnimationCurve in Unity 5.3: 4-float keys and a rotation order
- Status: EXPERIMENTAL. Asset system: Unity 5.3
- Finding: A 5.3 curve key is time, value, inSlope, outSlope (16 bytes, no tangent mode yet). The curve ends with m_PreInfinity, m_PostInfinity **and m_RotationOrder**. Guessing a tangent mode broke every script with a curve field.
- Evidence: Mac. One object's bytes read by hand (a default ease curve: (0,0,0,1), (1,1,1,0)) settled it; every curve-bearing script then decoded exactly.
- Limits: 5.3. Later versions add tangent and weighted modes.

### UNI-117 -- Check decoded values, not only sizes: every reference must resolve
- Status: EXPERIMENTAL. Asset system: Unity (any hand- or IL-generated layout)
- Finding: After the exact-end test, walk every PPtr in the decoded data. Each must name a file the file's externals list and an object that file has. A layout that is the right size but reads a field at the wrong place usually produces a garbage reference, so this catches what the size test can't.
- Evidence: Mac, tens of thousands of script references, 0 bad.
- Limits: says nothing about non-reference fields.

### UNI-118 -- MonoScript's assembly name can be the long form
- Status: EXPERIMENTAL. Asset system: Unity 5.x
- Finding: `m_AssemblyName` is usually `X.dll`, but for some scripts it is `X, Version=..., Culture=..., PublicKeyToken=...`. Split at the first comma before looking up the assembly.
- Evidence: Mac. One visual-scripting runtime's scripts had no layout until this was handled.
- Limits: none.

### UNI-119 -- Unity 5.3's compiled shader: the text keeps only an index; the programs sit in one LZ4 blob
- Status: EXPERIMENTAL. Asset system: Unity 5.0-5.4 player builds
- Finding: `m_Script` keeps the ShaderLab text with `GpuProgramIndex N` per SubProgram. `m_SubProgramBlob` is one raw LZ4 block (`decompressedSize` given). It holds a count, then (offset, length) per entry. Each entry is: i32 version (201509030 in 5.3), i32 GPU program type (9/10 d3d9 vs 2.0/3.0, 11/12 ps 2.0/3.0, 15+ d3d11), three stats ints, the keyword strings (each aligned to 4), the program bytes, then bindings. The bindings aren't needed for d3d9, whose bytecode carries its own CTAB. The vertex and fragment SubPrograms carry separate keyword lists; pair them with Unity's per-stage rule.
- Evidence: Mac. A whole build: 141 shaders, 8,613 d3d9 programs read.
- Limits: 5.5+ moved to a serialized parsed form; d3d11 entries prefix the DXBC with a header (not read here).

### UNI-120 -- D3D9 SM2/SM3 bytecode translates to GLSL ES 1.00 by rule, with names from the CTAB
- Status: EXPERIMENTAL. Asset system: any engine that ships D3D9 bytecode (Unity 4/5 "d3d9" programs; the method is generic)
- Finding: The token format is public and small: version, comment (CTAB), instruction tokens with a length field, dst/src parameters, `dcl` usages, `def`/`defi`/`defb`. The rules that matter: - one statement per instruction, write masks kept; - RSQ, LOG and POW on |x|; CMP is `>= 0`; texkill tests the masked components; M4x4-style macros read consecutive registers; MOVA rounds to nearest; - the constant bank becomes a uniform array bound by CTAB name, with matrix registers as rows or columns per the CTAB class, and arrays by element; - `loop` over an integer uniform becomes a constant-bound loop with a break (GLSL ES Appendix A); - SM3 vertex outputs go to varyings by semantic, keeping each register's component positions: fxc packs and swizzles them differently on each side.
- Evidence: Mac. 8,597 of 8,613 programs translated (the rest use volume textures). 9,104 of 9,104 files pass strict GLSL ES 1.00 (glslangValidator). 4,552 of 4,552 pairs compile and link on the Mac driver. One pair was read by hand against the engine's own shader math. A real scene draws with every material on its own shaders.
- Limits: no volume textures, no call/label subroutines (none met), no shift-scale (SM1). texldl in a fragment program needs EXT_shader_texture_lod.

### UNI-121 -- Flat / Trilight ambient: the stored ambient probe is stale; compute it from the colours
- Status: EXPERIMENTAL. Asset system: Unity 5.x
- Finding: RenderSettings stores an L2 ambient probe, but the engine reads it only in Skybox ambient mode. In Flat and Trilight modes it builds the SH from the colours at run time. The stored probe in a Flat scene can hold garbage (NaNs, integers). Read it only when `m_AmbientMode == 0`.
- Evidence: Mac. One scene's stored probe was garbage. Built from the flat colour, the lighting is right.
- Limits: the Trilight projection here is an approximation of the engine's.

### UNI-122 -- Unity makes some shader textures at start: a port has to make them too
- Status: EXPERIMENTAL (the lookup's formula unconfirmed). Asset system: Unity 5.x (forward rendering, Standard shader low tier)
- Finding: Two textures that the shaders sample aren't in any build file; the engine generates them: - the point/spot attenuation ramp (`_LightTexture0` / `_LightTextureB0`): 1 / (1 + 25 d²/r²), forced to zero over the last 36 % of d²/r²; - Standard's low-tier specular lookup (`unity_NHxRoughness`): x = (R·L)^4, y = perceptual roughness, value = specular / 16. Rebuilt here as normalised Blinn-Phong in the engine's "RDF" form; that formula is a reconstruction, to calibrate against the real game.
- Evidence: Mac. With these, scenes draw lit; without them, black or noise.
- Limits: the lookup's exact formula is in closed engine code.

### UNI-123 -- Every quality level with 0 pixel lights: the lights' render mode decides
- Status: OBSERVED. Asset system: Unity forward rendering
- Finding: A game can ship every quality level with `pixelLightCount = 0`. Then the per-pixel lights are exactly the "Important" ones (one additive pass each) plus the brightest directional light. "Auto" lights go to vertex lighting or SH. Read the light render modes before planning the pass count. One scene here gives some objects 9 additive passes.
- Evidence: Mac. The quality settings and the scene's light modes were read and the forward rules reproduced.
- Limits: none

### UNI-124 -- Unity 2017.4 files are serialized format 17; a reader for 2021-era Unity opens them unchanged
- Status: OBSERVED (one game; reproducible with tools/ShepProbe). Asset system: Unity (Mono)
- Finding: Unity 2017.4 player files are serialized format 17 with the type trees stripped. An asset reader written for 2019-2021 players (which reads format 17+) opens them as they are: header, type table, object table and externals. Only the per-class field layouts are missing, and they can go in through a fallback type-tree hook. No reader patch is needed. The 4.5 and 5.3 ports, by contrast, need their own reader or a format-15 patch.
- Evidence: reading files. Every data file of one 2017.4.40f1 build was opened with Shepherd.Assets' own built DLL. Each object read stopped at Shepherd's own message "no type tree for GameObject (class 1); register a fallback", never at a format error.
- Limits: Mono builds checked; IL2CPP builds use the same file format but the scripts' layouts must come from metadata instead of IL. Asset bundles carry type trees and need no fallback.

### UNI-125 -- Different type hash does not mean a different byte layout
- Status: OBSERVED (one 2017.4 game against one 2021 game's bundle trees). Asset system: Unity (Mono)
- Finding: The 16-byte "old type hash" per class in a format-17 type table matches a newer Unity's hash when the layout is the same. When the hashes differ, the newer tree can still read every object to exactly its byte size, because renamed fields or changed flags alter the hash but not the bytes. So try the newer tree anyway and accept it only under the exact-end rule (next finding). Ten common built-in classes read exactly with 2021-era trees from another game's bundles: GameObject, Transform, MeshFilter, AudioClip, Animator, AnimatorController, RectTransform, AudioListener, FlareLayer and TextAsset. Four of them had the same hash and six didn't.
- Evidence: reading files. Every object of those ten classes ended exactly at its stored byte size, with zero misses.
- Limits: the other ~45 built-in classes in use (Mesh, Texture2D, Material, Shader, Light, Camera, colliders, ParticleSystem...) changed between 2017.4 and 2021 and need their own 2017.4 layouts.

### UNI-126 -- Hand-written layouts: try each point-release variant and keep only the one that ends exactly
- Status: OBSERVED. Asset system: Unity (any)
- Finding: Without type trees, a hand-written class layout is trusted only if it ends exactly at each object's byte size (the "exact-end" rule). Unity 2017.x layouts differ between point releases. Write each known variant (2017.1 / 2017.2+ / 2017.3+), try them all on every object, and keep the one that ends exactly. Add a negative control: an older version's layout must fail on the same objects, or the check proves nothing.
- Evidence: reading files. With this rule, layouts for Texture2D, Cubemap, Mesh, Material, Shader, AudioClip, Light, MonoScript, LightmapSettings and VideoClip had 0 misses across every object of those classes in one 2017.4.40f1 build. The negative control (the 5.3 Texture2D layout) failed on every texture.
- Limits: an exact end shows the field sizes add up, not that each field has the right meaning. Field meanings still need a sanity check (texture sizes, triangle counts, clip lengths).

### UNI-127 -- Unity 2017.4 layout details that each cost a parse miss
- Status: OBSERVED. Asset system: Unity (2017.x)
- Finding: Details of 2017.4.40f1 that broke a first-guess layout: - MonoScript ends with an unaligned bool (isEditorScript). - Light stores its baking output after the halo, then the area size. - Shader: each StructParameter has four ints, and `m_ShaderRequirements` (int32) exists from 2017.2. - LightmapSettings ends with an unaligned bool. - VideoClip has width, height and pixel-aspect-ratio fields, and its last byte is unaligned. - Texture2D (2017.3+) adds a fallback format and wrapW. - Mesh submeshes are 48 bytes, with baseVertex. - A pass's light mode is a tag inside the pass state, spelled `LIGHTMODE` in capitals: look tags up case-insensitively.
- Evidence: reading files. Each was a parse miss under the exact-end rule until fixed. After the fixes there were 0 misses.
- Limits: 2017.4.40f1. Other 2017.x point releases may differ (hence the variants).

### UNI-128 -- 2017.4 stores shaders parsed, with the programs as per-platform LZ4 blobs; a D3D11-only build has nothing but DXBC
- Status: OBSERVED (format). The DXBC front end is THEORETICAL (not built).. Asset system: Unity (2017.x)
- Finding: A 2017.4 Shader object holds a parsed SerializedShader: passes, render state, tags, keyword names, and every program's constant, texture and sampler bindings by name. The compiled programs sit in one LZ4 block per platform (platforms / offsets / compressed lengths / decompressed lengths / one blob), with no source text. A build for Windows D3D11 only ships Direct3D 11 bytecode (DXBC, almost all shader model 4.0) and no D3D9 or GL programs. Each DXBC program carries its own RDEF reflection (constant buffer and variable names). So the path to Cg on the Vita is a DXBC SM4 front end into a translator, with bindings and variant keywords taken from Unity's parsed form. SM4 is a documented, regular token format and simpler than SM5.
- Evidence: reading files. All shader objects parsed exactly. The DX11 blobs decompressed to their stated sizes. No other platform had programs.
- Limits: builds that include OpenGLCore or GLES programs give an easier path (GLSL text). Check the platform list first.

### UNI-129 -- Unity 2017.4 splits the engine into module DLLs, so an icall census must cross modules by type name
- Status: OBSERVED. Asset system: Unity (Mono, 2017.2+)
- Finding: 2017.x players split the engine into ~47 `UnityEngine.*Module.dll` files. `UnityEngine.dll` is a facade of type forwards, and game code references the modules directly. A walk from the game's calls to reachable internal calls must follow MemberRefs across modules by type name, or most of the native surface is missed. The layout is the same as modern Unity's, so bindings can follow a 2021-based engine's own type and module split.
- Evidence: reading files (System.Reflection.Metadata walk over the player's Managed folder).
- Limits: Unity 5.x and older have one UnityEngine.dll.

### UNI-130 -- Players ship modules the game never uses; check references and scene components before binding
- Status: OBSERVED. Asset system: Unity (2017.x+)
- Finding: A 2017.4 player includes Timeline, UNET, Analytics and SpatialTracking whether or not the game uses them. Count a module only if a game assembly references it or a scene holds one of its components (for example a PlayableDirector for Timeline). Otherwise its icalls inflate the binding list.
- Evidence: reading files. In one game none of the four was referenced and no scene held their components, so they were left out of the census.
- Limits: a game can add components at run time by type name. Grep the IL for the type names too.

### UNI-131 -- Engine fit: what a Unity 2017.4 game calls that a 2021-based engine lacks, by area
- Status: OBSERVED (one game; the "new" column depends on its middleware: Post Processing Stack v2 plus a CommandBuffer-based volumetric-light package). Asset system: Unity (Mono 2017.4) against Shepherd (2021-based)
- Finding: Newer Unity fits a 2021-based engine better. Only 17 % of the reachable icall names are 2017-only, against 27 % for a 4.5 game and 23 % for a 5.3 game. About 40 % were already in the engine. Of the missing ones, two thirds are also needed by 4.5 / 5.3 ports: the old Animation component, Unity's own AudioSource, the OnGUI system, Input, SystemInfo, QualitySettings, GL and RenderTexture. The rest are new with 2017.x APIs or the middleware 2017-era games ship: CommandBuffer, VideoPlayer, ParticleSystem modules, UnityWebRequest, XRSettings and Projector.
- Evidence: reading files. The census found 1,104 reachable icalls (956 distinct after name normalising), matched by normalised name against the engine's implemented list (1,241) and Unity 2021's icall manifest (8,879).
- Limits: icall names only, not behaviour. A matched name can still differ in arguments between versions.

### UNI-132 -- FSB5 Vorbis: most setup headers regenerate with stock libvorbis; a few do not
- Status: OBSERVED. Asset system: Unity (5.x-2017.x, FMOD audio) and any FMOD FSB5 game
- Finding: Unity 5+ and 2017 store Vorbis clips in FMOD FSB5 banks without the Vorbis setup header (the codebooks). Each clip names its setup by a CRC32. Asking libvorbisenc for the setup header at each channel count, sample rate and quality, and matching the CRC, regenerates most setups exactly, so the clips can become plain Ogg. The same setup CRCs recur across games from the same toolchain, so a CRC -> (channels, rate, quality) table built once serves later games. A minority of setups match no libvorbis setting: every quality on a 0.0001 grid, every common rate, mono and stereo. Those clips need another route: a wider encoder search (other libvorbis versions), recording from the running game with the host output muted, or a silent stub.
- Evidence: reading files plus the Mac's libvorbisenc. Six distinct setups in one 2017.4 game: three were already known from a 5.3 game, two more regenerated exactly (CRC match), one (mono, 44.1 kHz) matched nothing.
- Limits: the unmatched setup may come from a different libvorbis version or FMOD's own encoder settings. Untested.

### UNI-133 -- Unity VideoPlayer clips: re-encode one set to Vita-safe H.264
- Status: THEORETICAL (re-encode and playback not run). No B-frames is already VERIFIED in Shepherd for the AVC decoder.. Asset system: Unity (2017.x VideoPlayer)
- Finding: 2017.x games play cutscenes through VideoPlayer (VideoClip objects; the movie bytes sit in a side file), not the old MovieTexture. Builds may ship each clip twice: a Baseline-profile `.m4v` set for old Windows and a Main-profile `.mp4` set. Pick one set and re-encode it to Vita-safe H.264: 960x544, no B-frames (small reorder buffer), AAC audio kept or moved to the engine's audio path. Feed it to the engine's AVC path from a VideoPlayer binding (the VideoPlayer icalls are few).
- Evidence: reading files (VideoClip layout parsed exactly; 1280x720 at 24 fps, AAC). The re-encode is not done yet.
- Limits: a Baseline-profile set already has no B-frames. Whether it could skip the re-encode at 720p depends on the decoder's size and level limits, which is untested here.

### UNI-134 -- Look for the game's own texture streaming before designing one
- Status: OBSERVED (the behaviour in the code); speed on the Vita THEORETICAL. Asset system: Unity (any)
- Finding: Some PC games already stream their heaviest texture sets through `Resources`: they load a set when the camera arrives at a close-up view and unload it on leaving, and pull level objects in from a Resources folder. Keep that behaviour and cap those sets like the rest. It is exactly what the Vita needs, but the engine's `Resources.LoadAsync` must keep up. Most of a large `resources.assets` may be such per-view sets, not per-scene load.
- Evidence: reading files (decompiled loader classes plus where the textures sit).
- Limits: only where the game does it. Check the size of `resources.assets` against the scenes first.

### UNI-135 -- Set the Vita's quality through the game's own tier code
- Status: THEORETICAL (not run). Asset system: Unity (any)
- Finding: PC Unity games often carry their own quality-tier system: per-effect thresholds for DOF, bloom, volumetric lights, SSAO, motion blur and chromatic aberration, plus shader LOD switches. Shaders often have a low-LOD sub-shader (for example LOD 200 beside 400). Make the Vita default the game's lowest tier by answering the game's own settings code, rather than stripping effects in the engine, and keep the higher tiers as A/B arms. The low sub-shader is a ready-made cheap path to translate first.
- Evidence: reading files (tier classes in the game code; LOD 200 sub-shaders in the main materials' shader).
- Limits: some games pick tiers from GPU names or benchmarks. Find where the tier is chosen and answer there.

### UNI-136 -- Post Processing Stack v2 at a low tier without compute shaders
- Status: THEORETICAL. Asset system: Unity (2017.x-2019.x with Post Processing Stack v2)
- Finding: PPv2's compute shaders only bake the colour-grading LUT and run auto exposure and multi-scale AO. At a low tier with AO and auto exposure off, bake the LUT once at repack time from the profile, then run vignette and grading in one final pass. Bloom at quarter size and DOF at half size; AO, motion blur and chromatic aberration as OFF arms.
- Evidence: reading files (the package's shader list and the scenes' profiles).
- Limits: a profile that animates grading at run time needs re-baking or a live LUT (see GPU-001).

### UNI-137 -- Count non-kinematic rigidbodies and joints before porting a physics engine
- Status: OBSERVED. Asset system: Unity (any)
- Finding: A touch-driven 3D game may use physics only for ray picking: every rigidbody kinematic and no joints. Then the port needs colliders and raycasts, not a simulation. Count `isKinematic` across every scene and look for joints before committing to a 3D physics engine. Cloth components can usually be frozen or baked.
- Evidence: reading files (per-scene component census: all rigidbodies kinematic, no joints).
- Limits: games with real simulation (stacking, ragdolls, vehicles) need the engine.

### UNI-138 -- Touch on a Unity PC game: two icalls when it uses Unity's own touch API
- Status: OBSERVED (code path); on device THEORETICAL. Asset system: Unity (5.x-2017.x)
- Finding: Some PC Unity games read Unity's own touch API (`Input.touchCount` / `Input.GetTouch`) on Windows touch screens and fall back to the mouse. Then the Vita engine only has to answer those two icalls from the front touch panel. The game's gesture code runs untouched, and `Application.platform` can stay a desktop player, so mobile-only code paths stay off. Check any OS-version gate in the game's code (`SystemInfo.operatingSystem` checks against old Windows strings) and report a string that passes.
- Evidence: reading files (decompiled input classes; no native touch DLL in the build).
- Limits: games that use a native Windows touch DLL need a stand-in for it instead (the 4.5 port's case).

### UNI-139 -- 2017.4 Mono is still the .NET 3.5 profile
- Status: OBSERVED. Asset system: Unity (Mono, up to 2017.x with the .NET 3.5 runtime)
- Finding: A 2017.4 Mono player on the legacy scripting runtime references mscorlib 2.0.0.0, so the same reference remap as 4.5 / 5.3 games applies. Everything else it used resolved on .NET 8, except the multi-dimensional array accessors the runtime provides itself.
- Evidence: reading files (assembly references; BCL census resolved by reflection on .NET 8).
- Limits: 2017.x games set to the .NET 4.6 scripting runtime reference mscorlib 4.0.

### UNI-140 -- Hand-written type trees through the fallback hook read 2017.4 files with the engine's own reader, unchanged
- Status: OBSERVED. Asset system: Unity (Mono 2017.4) with Shepherd.Assets
- Finding: For a player built without type trees, write each class's layout as a type tree (the node list Unity itself stores) and register it through the reader's fallback hook, per (class, type hash). The engine's own tree reader then decodes the files with no reader patch. Accept a tree for a hash only if it reads every object of that hash to exactly its byte size across the whole build. Variants for point releases are tried in order.
- Evidence: reading files on the Mac. 18 built-in classes, every object of each across the build ended exactly on its last byte, read by Shepherd's TypeTreeReader. The same trees shifted by one 4-byte field fit 0 objects. The check takes ~5 s.
- Limits: MonoBehaviour script fields are not covered (heads only); they need per-script trees built from the IL.

### UNI-141 -- Writing type trees: what the reader looks at, and the TypelessData trap
- Status: OBSERVED. Asset system: Unity (any) with a type-tree reader like Shepherd.Assets'
- Finding: A tree reader only uses node levels, leaf type names (bool, UInt8, int, float...), the string / vector / map / PPtr / TypelessData shapes, the PPtr path-id size (8 bytes = 64-bit) and the align-after flag (0x4000). Struct names are free. A `TypelessData` node must have its two children (int size, UInt8 data). A childless one is classified as an empty struct and silently reads nothing, which shifts every field after it.
- Evidence: reading the reader's classifier; the mesh tree's vertex blob reads exactly with the two children.
- Limits: readers that special-case TypelessData by name alone are not affected.

### UNI-142 -- Unity 5.x-2017.x vertex data: 8 channels, streams back to back, each start aligned to 16 bytes
- Status: OBSERVED. Asset system: Unity (5.x-2017.x)
- Finding: The vertex data has 8 channels (position, normal, colour, uv0-3, tangent; 2018+ has more) and no stream table. Each stream's stride is its channels' sizes (dimension x format size: 0 float32, 1 float16, 2 colour bytes, 3 byte, 4 uint32). Streams follow one another, each starting at a 16-byte boundary. Index buffers are 16- or 32-bit (index format field), and a sub-mesh's base vertex must be added to its indices.
- Evidence: Mac. The decoded meshes draw correctly from the scene's own cameras, with no stray triangles.
- Limits: 2018.3+ may stream mesh data to a side file (StreamingInfo); this layout has none.

### UNI-143 -- A Gate 0 texture estimate from PreloadData overcounts what a scene draws
- Status: OBSERVED. Asset system: Unity (any)
- Finding: Counting a scene's own shared-assets file plus everything PreloadData pulls in counts every texture the scene can load, including close-up sets, cubemaps and particles. What the scene actually draws at start was about 37 % of that estimate at the same size cap. Measure the draw set (active, enabled renderers at LOD 0, the materials' used slots) before setting a texture tier from a Gate 0 table. Keep the tier mechanism, but budget it from the draw set plus what the game streams.
- Evidence: Mac (pack summary vs the Gate 0 table for the same scene and cap).
- Limits: scenes that enable most of their content at once come closer to the PreloadData count.

### UNI-144 -- Shepherd's TextureDecoder returns top-down rows; GL wants Unity's bottom-up order
- Status: OBSERVED. Asset system: Unity (any) with Shepherd.Assets
- Finding: `TextureDecoder.Decode` flips Unity's bottom-up rows to top-down (for PNG writing). For a GL / vitaGL upload, flip them back (`FlipRows`), or decoded textures (BC7, RGBAHalf, RGBA32...) come out upside down while DXT kept as blocks does not.
- Evidence: Shepherd's source comment and its trailing FlipRows. Decoded and DXT textures agree on the Mac after the second flip.
- Limits: none.

### UNI-145 -- Script layouts from IL, fitted per type hash: a whole 2017.4 build exact on one rule set
- Status: OBSERVED. Asset system: Unity (Mono, 2017.x; the same method applies to 5.x and to IL2CPP after the IL is rebuilt)
- Finding: Files without type trees store a 16-byte layout hash per script type, and the MonoScript gives the class. Generate the script's serialized layout from its IL (System.Reflection.Metadata), following type forwards across the split engine modules and walking generic base classes with their type arguments. Register the tree for that hash only if it reads every object of the hash to exactly its byte size. On one 2017.4 build every scripted object across all scenes, prefabs, Resources and ScriptableObjects fit on the first rule set (game code, a cutscene library, Post Processing v2, TextMeshPro, uGUI, a visual-scripting runtime, UnityScript). The decoded values look right.
- Evidence: reading files on the Mac. A few hundred layouts, about twelve thousand objects, 100 % exact, ~3 s.
- Limits: [SerializeReference] (2019.3+) and generic custom fields (2020.1+) are outside 2017's rules.

### UNI-146 -- Unity 2017.x serializer rules that the data actually pins (and two it does not)
- Status: OBSERVED. Asset system: Unity (Mono 2017.x)
- Finding:  - Pinned by the data: bool, (s)byte, (u)short and char script fields are each followed by an align to 4 (inside arrays the elements are packed and the array is aligned after). About half the layouts fail without that. - AnimationCurve keys are 4 floats: time, value, inSlope, outSlope. The weighted fields are 2018.1+. - GUIStyleState is a background PPtr and a colour, with no scaled backgrounds. - Not pinned in this game: enum width (underlying type vs int32) and the class nesting depth limit (7). The game has no small enums and no deep nesting, so another game must check both.
- Evidence: reading files. For each rule, the alternative was tried on every layout: the align rule is pinned by about half of them, the keyframe rule by a handful, the style rule by two.
- Limits: the .NET 3.5 profile; 2018+ differs (keyframe weights, more types).

### UNI-147 -- A layout negative control must be judged per layout, not per object
- Status: OBSERVED. Asset system: Unity (any)
- Finding: With one extra 4-byte field at the front, a wrong tree still ends exactly on about 0.5 % of single objects by coincidence, where the data has long runs of near-identical values such as repeated curve keys. Across all objects of one layout hash it never fits. So a layout is accepted only when every object of its hash ends exactly, and the negative control is judged the same way.
- Evidence: reading files. 66 single objects of ~12,600 fitted the shifted trees; 0 of ~400 layouts did.
- Limits: a layout with only one or two objects gives a weak test either way. Say so when it decides something.

### UNI-148 -- DXBC (SM4) -> GLSL ES 1.00 for a whole Unity 2017 build, with Unity's own reflection
- Status: EXPERIMENTAL (Mac / Vita3K; the device decides). Asset system: Unity (D3D11-only PC builds; any SM4 / SM5 bytecode)
- Finding:  - Translate each vertex / pixel program pair one statement per DXBC instruction. Registers become vec4s, and every value is a float number (integers as their value, exact to 2^24). - Comparison masks (0xFFFFFFFF / 0) become 1.0 / 0.0. The compiler's idioms (`and` with 1.0f, `movc`, `or` of masks) then stay exact without any bit operations, which GLSL ES 1.00 lacks. - Constant buffers become uniform vec4 arrays named after Unity's cbuffers, filled at run time by Unity's variable names and offsets. - Pixel inputs are matched to vertex outputs by semantic and index (register packing can differ between the stages). - Explicit-LOD samples in pixel programs use the bias form; shadow compares read as lit when the tier has no shadows. - Report what cannot be expressed instead of guessing it.
- Evidence: Mac, reading files. - Every pixel program of a build was paired and translated. - The low-tier corpus (every sub-shader at the tier's LOD, every forward pass and variant), 1,836 pairs: every file passed glslangValidator as strict GLSL ES 1.00, and every pair compiled and linked on the Mac's GL 2.1. - In Vita3K, all 36 programs one scene uses compiled and linked on the Vita's shader compiler (vitaGL + the owner's own libshacccg).
- Limits:  - Mask values used in integer arithmetic (as -1) would be wrong under the 1.0 convention. None were seen in the drawn programs, but no check exists for it. - Bit tricks with arbitrary constants are reported, not translated. - 3D textures (probe proxy volumes) read 0.

### UNI-149 -- Unity 2017 forward-base feeding, the parts that are not in the files
- Status: EXPERIMENTAL (brightness to be calibrated against the real game). Asset system: Unity (5.x-2017.x built-in forward renderer, linear colour)
- Finding:  - The ambient probe stored in RenderSettings is the skybox one. With flat or trilight ambient, Unity builds the ambient SH at run time from the colours: flat = L0 only, trilight = L0 + the up/down gradient in L1y. Feed the stored probe and objects with no light probes go black. - Light colour with lightsUseLinearIntensity off: (colour x intensity), then gamma -> linear. - Material colour properties go to linear unless the property has the [Gamma] flag. - Shaders read matrices from constant buffers column by column (column-major registers).
- Evidence: Mac. Unlit-by-ambient objects went from black to lit after the ambient rule; the stored probe was all zeros in a flat-ambient scene.
- Limits: the SH premultiply constants (basis x cosine-lobe convolution / pi) are the standard set and not yet checked against a real frame.

### UNI-150 -- Old-binding Unity (2017.x and earlier): a whole native-player stand-in fits on Shepherd's seam without Shepherd.Engine
- Status: EXPERIMENTAL (Mac, headless; the Vita is offline). Asset system: Unity 4.x-2017.x (the "old bindings": INTERNAL_get_X(out), INTERNAL_CALL_X, no _Injected), Mono builds
- Finding: Shepherd.Engine is compiled against a 2019+ UnityEngine and its icall keys are the new-binding names, so it cannot host an old-binding game. Shepherd's Rewriter and Hooks are version-neutral and work as they are (6,120 icalls rewritten, 0 unsupported). A separate stand-in on the same `Icalls.Call(id, args)` seam took a 2017.4 game from scene 0 through its menu to its first level with 0 missing calls: ~300 calls on that path, most of them object / transform / scene / material state. - Native objects: a 16-byte native block per object, the instance id at offset 8, behind `m_CachedPtr` (Object.GetInstanceID reads it there); destroy = zero `m_CachedPtr` (Unity's fake null follows). - MonoBehaviours: GetUninitializedObject, the parameterless constructor run, then the serialized fields; build every record of a scene / prefab first, then construct all, then deserialize all (references between scripts then find constructed objects). - Property icalls nobody wrote yet can just keep their value per object (get_X / set_X / INTERNAL_get_X(out) / INTERNAL_set_X(ref)); count them apart from real stand-ins so nothing hides.
- Evidence: Mac, one game, 4,448 frames (74 s of game time), 0 exceptions, 0 missing calls.
- Limits: nothing drawn yet; one game.

### UNI-151 -- .NET 8 hosting a Unity .NET 3.5-profile game: the BCL remap is free, one shipped DLL is not
- Status: EXPERIMENTAL (Mac). Asset system: Unity Mono builds on Shepherd's CoreCLR (Mac) host
- Finding: references to Unity's mscorlib / System / System.Xml / System.Core 2.0-3.5 bind to .NET 8's facades on their own (lower version requested, TPA wins); keep Unity's own BCL files out of the resolver. But a Unity package DLL (`com.unity.postprocessing.Runtime.dll`) fails CoreCLR's loader as shipped ("The access code is invalid", 0x8007000C) while its IL is fine: read and written back by Cecil, unchanged in content, it loads. A file's name is not always its assembly's name: index the resolver by AssemblyName.GetAssemblyName.
- Evidence: Mac, .NET 8; the re-emitted DLL loads and the game's post-processing code runs.
- Limits: the Vita's Mono runtime may accept the original; untested there.

### UNI-152 -- Steamworks.NET compiled into firstpass escapes a by-file-name Steam pass
- Status: EXPERIMENTAL (Mac). Asset system: any Unity game with Steamworks.NET as source (not as com.steamworks.net.dll)
- Finding: a Steam stub pass keyed on `com.steamworks.net.dll` misses Steamworks.NET built into Assembly-CSharp-firstpass (here 817 CSteamworks + 8 sdkencryptedappticket P/Invokes). Stub every P/Invoke in the game's own assemblies to "return default, zero the outs" and no-op the `TestIfAvailable*` guards; the game then logs only its own "SteamAPI_Init() failed" and carries on.
- Evidence: Mac; the game's menu and first level run with Steam absent.

### UNI-153 -- Unity old-binding quirks a stand-in must copy
- Status: EXPERIMENTAL (Mac). Asset system: Unity 2017.x (some older)
- Finding:  - `mesh.triangles = x` calls the indices icall with sub-mesh -1 = the whole mesh as one sub-mesh (NGUI's draw calls do this every frame). - TrackedReference equality (AnimationState and friends) compares `m_Ptr`: a state object with `m_Ptr` 0 equals null. - `GetComponent<T>()` passes a CastHelper pointer; the result is written one pointer below it. - Unity class ids map to managed types across ALL engine modules: load every UnityEngine.*Module before building the map, or components from a not-yet-loaded module (ParticleSystem, Animation) come back as plain Objects and fields typed with them null. - Async scene loads: progress stops at 0.9 until allowSceneActivation; games gate on it (here a music fade). - The player's QualitySettings in 2017.4 has no per-platform map: m_CurrentQuality, the tiers, m_StrippedMaximumLODLevel.
- Evidence: each one was a crash or wrong answer in the first runs, gone after the fix.

### UNI-154 -- FAILED: a headless route that waits for the boot scene to unload never fires
- Status: FAILED (the scene-unload signal); the destroyed-object signal EXPERIMENTAL (Mac). Asset system: Unity (any), headless test routes
- Finding: a route that waits for "the boot scene is gone" before pressing a menu button never fires when the menu loads ADDITIVELY: the boot scene stays loaded for the whole session. What worked: wait for the boot script's object to be destroyed (or for the menu scene's sceneLoaded), then a fixed number of frames.
- Evidence: Mac; the first runs sat in the menu for the whole frame budget; the destroyed-object check fired on the next run.
- Limits: games that load the menu in Single mode do unload the boot scene.

### UNI-155 -- FAILED: counting run-time objects as "objects with no source file" undercounts
- Status: FAILED (by source file); the instance-id rule EXPERIMENTAL (Mac). Asset system: Unity (any), binding reports
- Finding: Instantiate copies keep their prefab's source file, so "no source file" counts only `new GameObject()` objects. Unity's own rule works: objects made at run time have NEGATIVE instance ids, loaded ones positive.
- Evidence: Mac; the first report undercounted a level's run-time objects; by instance id they were about a quarter of the level.

### UNI-156 -- FAILED: 2017.4 manager layouts guessed from newer Unity
- Status: FAILED (the guessed fields); the corrected trees OBSERVED (one build, exact-fit check). Asset system: Unity 2017.4 (hand-written type trees for a build without them)
- Finding: two fields a newer Unity has are NOT in 2017.4's player managers, and guessing them breaks the exact fit: QualitySettings has no per-platform map (its tail is `m_StrippedMaximumLODLevel`), and a TagManager sorting layer is name + uniqueID only (no `locked`). Fit each manager against the build's own bytes before trusting a guessed tree.
- Evidence: reading files; the guessed trees failed the exact-fit check, the corrected ones read every object exact.

### UNI-157 -- Unity clips on Shepherd's shepaudio: resample at pack time; AAC only for streamed, IMA4 for the rest
- Status: EXPERIMENTAL (Mac). Asset system: Unity (any) audio on shepaudio
- Finding: shepaudio mixes at 48 kHz and anything else takes its slower interpolating path, so resample on the Mac at pack time: macOS `afconvert` (`--src-complexity bats -r 127`) gives exactly floor(n * 48000 / rate) frames. AAC (`-f adts -d aac@48000`): the priming, measured by cross-correlation against the same resample to PCM, was 2112 on every take. Use AAC only for the engine's streamed clips (music / ambience) to stay under the hardware decoder's 8 streams; Apple IMA4 in CAF (`-d ima4@48000`) for the rest: bit-exact software decode, no hardware dependency, and shepaudio already streams ADPCM over 1 MiB and caches short takes. Unity's AudioSource loop flag is per source, so make two events per clip (one-shot, and the whole take looped).
- Evidence: Mac; every take decoded back: length exact (IMA4), level within 0.33 dB of the source; shepaudio's own check: 0 load failures, one-shots STOPPED on time (worst 5.3 ms), 0 underruns.
- Limits: IMA4 is about 4x Vorbis on the card; RAM is shepaudio's cache budget. sceAudiodec itself is still unverified on a device.

### UNI-158 -- Unity AudioSource mirrored onto an event mixer, game-visible state kept
- Status: EXPERIMENTAL (Mac). Asset system: Unity (old binding), any event mixer
- Finding: keep the play state the game reads (isPlaying, time) in the stand-ins, so the game's own logic does not change, and mirror play / stop / pause / seek / volume / pitch / mute into the mixer; stop a voice when its source is destroyed, disabled or its object inactive; mix to the UNSCALED clock (Unity's audio ignores timeScale). Headless: the mix goes to a WAV file and per-second RMS plus a hash, never to a device.
- Evidence: Mac; a boot-to-first-level route unchanged with sound on (same call counts, 0 failures), every started sound found a take.
- Limits: 3D sources play 2D so far.

### UNI-159 -- Unity 2019.4 icalls missing from Shepherd, by area and class
- Status: EXPERIMENTAL. Asset system: Unity (IL2CPP), and Unity (Mono) of the same version, since the icall names are the engine's own
- Finding: About half of what a Unity 2019.4 game calls into the engine matches Shepherd's keys exactly, because 2019.4 icall names are close to 2022.3's. What is missing, by area, with the Unity classes involved: - **Rendering:** CommandBuffer, Camera (more of it), QualitySettings, RenderSettings, RenderTexture, Light, Renderer, Gizmos, SpriteRenderer, TextMesh, GL, Mesh, TextGenerator, TouchScreenKeyboard, MeshFilter, Texture, ComputeBuffer, NavMeshPath. - **Animation:** legacy Animation + AnimationState, Animator (more of it), and Playables (PlayableHandle, PlayableGraph, output handles, clip and mixer playables). - **GUI / UI:** IMGUI (GUI, GUIStyle, GUIStyleState, GUIUtility, GUIClip, Event), Canvas, RectTransformUtility. - **Audio: all of Unity's own audio** (AudioSource, AudioClip, AudioListener, AudioMixer, AudioMixerSnapshot). Shepherd has none, because its first game used FMOD. - **Particles:** ParticleSystem plus its EmissionModule and MainModule. - **Input:** the legacy Input class, including touchCount / GetTouch. - **Physics:** Physics queries, Collider, Rigidbody, Physics2D. - **Core:** XRSettings, Analytics, SystemInfo, Cubemap / CubemapArray, Resources, UnityWebRequest, SceneManager, ImageConversion, AssetBundleManifest, Profiler. - **Video:** two more VideoPlayer calls.
- Evidence: reading files (Mac). Reached icalls were matched against Shepherd's `[Icall("...")]` keys on the text before "(". 1,075 reached, 518 matched (48 %). Missing by area: Rendering 261, Animation 82, GUI/UI 80, Core 56, Audio 31, Particles 19, Input 15, Physics 11, Video 2.
- Limits:  - One game, one version. Analytics and XR are linked in but never used for real; stubs will do. - Reach follows direct calls only, so the real need sits between the reached and the compiled-in counts. - Shepherd keys were taken from the private engine on 2026-11-27, which is newer than the public export.

### UNI-160 -- IL2CPP global-metadata v24.2+ layout
- Status: EXPERIMENTAL. Asset system: Unity (IL2CPP)
- Finding:  - Metadata v24.2 and later has a 264-byte header. The rgctx section is gone and custom attributes use per-image ranges. - Record sizes: type definition 92 bytes, method 32, field / parameter 12, image 40. Every section "count" in the header is a byte size, not a record count. - A reader can pick the layout by checking which record sizes divide the section sizes evenly. v24.0 / 24.1 use 104 / 100-byte types and 56 / 52-byte methods.
- Evidence: reading files (Mac), our own reader. Magic FAB11BAF. Every section parsed and cross-checked (counts tie out with the binary's registration).
- Limits:  - Seen in one Unity 2019.4 game. v27 and later (Unity 2020.2+) change the layout again. - Some games encrypt or obfuscate the metadata, which defeats a plain reader. Do not write how to undo that.

### UNI-161 -- What IL2CPP metadata + the machine code give back
- Status: EXPERIMENTAL. Asset system: Unity (IL2CPP), Windows x86-64 build
- Finding: Every name comes back: types, methods, fields, parameters and string literals. Field types, field offsets and method signatures come back too. **The whole C# declaration skeleton is mechanical; only the method bodies are missing.** How, with no symbols: - **Method code:** find each code-gen module through the pointer to its module-name string. Its method-pointer table is indexed by token RID - 1. - **Exact function sizes:** the PE `.pdata` table. - **Types:** the metadata registration is the struct holding the type-definition count twice (at indexes 10 and 12). It gives the full type table and the per-type field-offset tables.
- Evidence: reading files (Mac). 100 % of one game's field types (with offsets) and method signatures resolved. Under 5 % of all methods had no body.
- Limits:  - Seen on one Windows x86-64 build. ARM ELF (Android) and Mach-O builds need their own readers. - Field-offset tables can sit in the zero-filled tail of `.data`, where there is no file data. Treat them as all zeros; they are not errors.

### UNI-162 -- What IL2CPP does NOT give back
- Status:  - EXPERIMENTAL for folding and generics (seen). - THEORETICAL for inlining and attribute arguments (not checked here).. Asset system: Unity (IL2CPP)
- Finding:  - **Method bodies:** the IL is gone, so code comes back only by lifting or reading machine code. - **Inlined methods** leave no body of their own. - **Identical-code folding:** the compiler merges identical functions, so one address can carry several unrelated names. - **Shared generic instances** need the generic-method table before they can be named. - **Attribute arguments:** before metadata v29 they live in generated code, not in the metadata. The attribute types are in the metadata ranges.
- Evidence: reading files (Mac). Folding showed up as an empty game method resolving to a framework method's name in a spot check. The attribute-argument point was not checked here.
- Limits: the details depend on the compiler. This was MSVC on Windows; clang builds (Android, Apple) may fold differently.

### UNI-163 -- Finding which engine calls IL2CPP code makes
- Status: EXPERIMENTAL. Asset system: Unity (IL2CPP)
- Finding: IL2CPP still calls Unity's engine through icalls resolved by name strings (`UnityEngine.X::Method(args)`), so every icall the build can use is visible as a string. - The compiled-in strings give a ceiling. - A floor: scan for E8/E9 rel32 calls to known function starts plus `lea reg,[rip+disp32]` loads of icall strings, then walk the call graph from the game's own methods. - Add the UI and post-processing packages as roots too: they come back as IL, so they count as callers.
- Evidence: reading files (Mac). In one game the floor was about 71 % of the ceiling.
- Limits: virtual and delegate calls are not followed.

### UNI-164 -- Sizing a hand rebuild: machine code vs IL
- Status: EXPERIMENTAL. Asset system: Unity (IL2CPP), MSVC x86-64
- Finding: IL2CPP x86-64 code runs about 2.8 bytes per byte of IL. This was measured on methods shared by an IL build and an IL2CPP build of the same code framework. Use it to turn machine-code sizes into an estimate of hand work.
- Evidence: reading files (Mac). Ratio 2.77 over ~9,450 shared methods.
- Limits: one compiler and one code style; heavy generics or inlining shift it.

### UNI-165 -- Generated visual-scripting code is liftable
- Status: THEORETICAL (the lifter is not built yet). Asset system: Unity (IL2CPP)
- Finding:  - Visual-scripting tools that compile to C# (uScript) produce graph classes in one fixed shape: node fields, `local_N` fields, and `Relay_In_N` methods that call one node and relay on. - Each method's callees, field reads and writes and constants can be read from the machine code and re-emitted as C#. Equal callee and field lists is an exact check. - Measure how much of the code is generated before sizing a hand rebuild.
- Evidence: reading files (Mac). In one game such classes were the majority of the machine code. Spot check: one relay method read as pure pattern.
- Limits: only for generators with a fixed output shape. Bolt and other interpreted graphs keep their graphs as data instead, which is easier.

### UNI-166 -- A sister game's IL covers shared code
- Status: EXPERIMENTAL. Asset system: Unity (IL2CPP + Mono)
- Finding:  - If another game on the same in-house framework ships as Mono, its IL covers the shared code. - Match on type full name + method name + parameter count + parameter names, normalising compiler-generated names (digits to #). - Then diff each matched method against the IL2CPP machine code. Shared methods often gained a check or two.
- Evidence: reading files (Mac). About a third of one game's methods matched by name. A spot-checked shared method was call-for-call identical plus one new check.
- Limits: needs the porter to own both games; the donor's IL is game-derived and stays local.

### UNI-167 -- Option weighed and dropped: loading the Android IL2CPP library
- Status: THEORETICAL. Asset system: Unity (IL2CPP)
- Finding:  - The idea: load an Android `armeabi-v7a` `libil2cpp.so` with a so-loader and answer its icalls. - What it costs: - A second managed runtime in the process. IL2CPP's Boehm GC stops threads with signals, which the Vita doesn't have. - A binding that takes IL2CPP objects for every icall. - A serializer that writes scene data into IL2CPP objects. - The Android code version must match the PC assets field for field. - Judged costlier than rebuilding the code in C#.
- Evidence: reasoning from the Gate 0 counts (about 1,000 icalls to bind on the foreign ABI).
- Limits: a game too big to rebuild by hand might still justify it; nobody has shown it working for a Unity game.

### UNI-168 -- Bundles without type trees: harvest trees from the scene bundles
- Status: EXPERIMENTAL. Asset system: Unity (any backend), 2019.4 seen
- Finding:  - Asset bundles are often built without type trees, but scene bundles may still carry them: built-in classes plus MonoBehaviour layouts keyed by script hash. - Harvest those and register them as fallbacks (Shepherd.Assets' fallback-tree hook, keyed by class id, or class id + script hash). The tree-less bundles then read byte-exact.
- Evidence: Mac. 97.7 % of every object in one game read with the exact byte size, 0 mismatches.
- Limits: classes that never appear in a scene still need layouts from elsewhere.

### UNI-169 -- Type trees across Unity versions: which carry over
- Status: EXPERIMENTAL. Asset system: Unity
- Finding: 2022.3 type trees read 2019.4 GameObject, Transform, MeshFilter, Light and MonoScript exactly. Texture2D, Mesh, Material, Shader, Camera and the renderers differ, so they need their own version's tree.
- Evidence: Mac, byte-size check per object.
- Limits: only these two versions were compared.

### UNI-170 -- Real script trees are a free answer key for a layout generator
- Status: THEORETICAL. Asset system: Unity (IL2CPP)
- Finding: When a script layout generator works from IL2CPP metadata (serializer rules applied to the field list), check it first against every real MonoBehaviour tree the game ships. Only then trust it for the scripts that have no tree.
- Evidence: none yet; planned.
- Limits: needs at least some bundles with trees.

### UNI-171 -- Windows-only Unity builds may ship D3D11 shader bytecode only
- Status: EXPERIMENTAL. Asset system: Unity (2017.4+ Windows builds)
- Finding: A Windows Unity build can carry its shaders as DXBC (SM4/5) only: no GL, GLES or D3D9 variants. The shader translator then needs a DXBC front end. Check the shader platforms before planning shaders.
- Evidence: reading files (Mac). Platform 4 only, in every shader of one game.
- Limits: builds with "Auto Graphics API" off or extra APIs keep more variants.

### UNI-172 -- Unity VideoPlayer ships H.264; a Theora plugin may be dead weight
- Status: EXPERIMENTAL (the Vita side is THEORETICAL). Asset system: Unity 2019.4
- Finding:  - VideoPlayer clips can ship as plain m4v / mp4 (H.264), which re-encodes to 960x544 H.264 for the Vita's decoder at pack time. - A Theora wrapper DLL in the install may never be called. Check its imports before planning Theora.
- Evidence: reading files (Mac). The clips were H.264; nothing imported the Theora DLL.
- Limits: older games do use MovieTexture / Theora.

### UNI-173 -- Touch-first Unity games: answer Unity's touch API, not a DLL
- Status: THEORETICAL. Asset system: Unity
- Finding: Games designed for touch often keep a PC path that reads Unity's own Input.touchCount / GetTouch. Answering those from the Vita's front touch panel runs the game's own gesture code unchanged. Look for a touch DLL first; some games use one instead.
- Evidence: reading files (Mac): both calls reached from the game's input code.
- Limits: games with a native touch DLL need that DLL's calls answered instead.

### UNI-174 -- IL2CPP 2019.4: project-settings objects have no type tree in a player build; hand-build their 2019.4 layouts
- Status: EXPERIMENTAL. Asset system: Unity (IL2CPP / Mono), 2019.4
- Finding: A player build keeps type trees only in its scene bundles; the global-managers file (PlayerSettings, QualitySettings, GraphicsSettings, PhysicsManager, TagManager, BuildSettings, ResourceManager, and the rest) carries none. Their 2019.4 layouts are written by hand and each one is settled by the object's exact byte size (a reader that counts bytes read vs the object size). Two that catch people: `PlayerSettings.m_ActiveColorSpace` (1 = linear) decides the whole lighting pipeline, and `BuildSettings.buildGUID` is a 16-byte GUID, not a string.
- Evidence: reading files (Mac): every global-manager object read to its exact byte size once the layouts were right.
- Limits: layouts are version-specific; 2019.4 here.

