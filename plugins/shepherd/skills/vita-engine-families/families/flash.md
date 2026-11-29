# Flash (ActionScript 3 on RuffleVita)

Imported 2026-11-28 from the maintainers' notes across 14 ports, game-neutral, lightly edited. Statuses say where a result was seen
(real Vita / Vita3K / Mac / reading files); nothing since 2026-11-25 ran on a real Vita (the test unit was offline). Entries may
overlap; prefer the numbered VH / GT / TR / FA / EX / BN entries in `vita-knowledge` where both exist.

### FL-001 -- Steady 30 for a movie authored at an odd frame rate on the 60 Hz panel
- Status: EXPERIMENTAL (Mac). Shipped in device builds since 2026-11-10, but the device profile ran other pacing modes, so it has no device measurement.. Asset system: Flash (applies to any runtime whose content has a fixed authored rate that isn't 30 or 60)
- Finding: a movie authored at a rate between 30 and 60 judders on the 60 Hz panel: each frame shows for 1 or 2 refreshes unevenly. Only a locked 30 or a locked 60 looks smooth. Locking 30 works when the game runs exactly one frame per 2-refresh slot with a fixed step of 1000/30 ms, and timelines catch up to their authored rate with "quiet passes": when two timeline steps are due in one frame, the first runs playheads, construction and timeline frame scripts WITHOUT the enterFrame / frameConstructed / exitFrame broadcasts, so game code on those events still runs once per frame. The slot wait uses the vblank counter (`sceDisplayGetVcount`, `sceDisplayWaitVblankStart`; needs the SceDisplay stub); a late frame goes out at once.
- Evidence: Mac (real-time, ~4.5 min of a level): 30.0 fps in every 10 s window, timelines at the authored 34/s, worst frame 35-36 ms. The first attempt, holding finished frames run at the authored rate for a 30 Hz slot, was WORSE (26-27 fps, many gaps over 40 ms): frames not synchronised to the slot can't fill it. Game logic runs 30x/s instead of 34x/s: ~12 % less step work.
- Limits: needs logic that follows the clock (EX-007). Never mix with Smooth 60 (EX-008) or a timedemo.

### FL-002 -- Smooth 60 on the device: when step + drawing straddle 16.7 ms, frames alternate 16.7 / 33 ms
- Status: OBSERVED (real Vita, three logs). Asset system: Flash on RuffleVita (the V-Sync behaviour is any runtime)
- Finding: device numbers for EX-008. After the CPU work below (desktop -45..-52 % instructions per frame), the game step on the Vita fell from 20-29 ms to 8-18 ms per frame. With drawing still on the same core (4-9 ms), frames alternate between one and two refreshes: 28-55 fps, mostly 45-55. Not smooth, and not a steady 30 either; real 60 needs step + drawing under 16.7 ms every frame, or the drawing moved to another core.
- Evidence: real Vita, perf log lines (10 s windows): 2026-11-04 (old build) tick 20-29 ms, render ~5, ~31 fps; 2026-11-22 tick 8-13, render 3-5, 27-60 fps; 2026-11-25 tick 10-18, render 4-9, 28-55 fps.
- Limits: one game; windows with first-use art are excluded (see the next finding).

### FL-003 -- Freezes come from first-use art: line hitches up with falling free VRAM
- Status: OBSERVED (real Vita, one log; Mac counts). Asset system: Flash (any runtime that decodes and uploads pictures on first draw)
- Finding: in levels that otherwise fit their budget, every freeze was a window where free VRAM was falling: pictures unpacked and uploaded on their first draw, on the game's core. Windows with no new art had no frame over 40 ms. Read the free-VRAM line next to the frame-time line before hunting CPU work.
- Evidence: real Vita, 2026-11-25: 11-18 frames over 40 ms per 10 s (worst 70-430 ms) only while free VRAM fell 64 -> 12 MB; 0 in windows with no new art. Mac: 36-77 ms of unpacking per level start; texture uploads 1-3 ms on the Mac (Vita cost unmeasured). "Shape" time was mostly picture unpacking nested inside bitmap fills.
- Limits: a runtime that decodes at load time doesn't have this; its cost moves to the load.

### FL-004 -- Unpack pictures ahead on a spare core, queued by first use
- Status: EXPERIMENTAL (Mac; the build carrying it never ran on the device before the card failed). Asset system: Flash on RuffleVita (any runtime with lazily decoded pictures)
- Finding: a helper thread on core 2 unpacks a movie's pictures ahead and parks the pixels; the first draw takes them (waiting only if the helper is on that very picture). Two gotchas shaped it: (1) a game that loads every level file at boot would queue every level, so a movie's group is queued only on its first picture use, and the same rule's other groups are then let go (queued jobs dropped, parked pixels freed); (2) unpacking in id order filled the memory cap with the wrong pictures, so each first use moves the group's next N pictures (N = 12) to the front as urgent, ignoring the cap: animation frames are usually consecutive ids. Rules are per game (movie-name prefix + MB cap).
- Evidence: Mac A/B, 8000 frames per level, screenshots identical (9/9 per level): unpacks left on the game core after the level start 85 -> 1, 226 -> 10, 93 -> 2, 142 -> 2.
- Limits: the texture upload stays on the GL thread. The cap must fit beside the game's own memory.

### FL-005 -- Drawing on a second core behind one GL lock: the gotchas
- Status: EXPERIMENTAL (Mac only). Asset system: Flash on RuffleVita (any runtime with a command-list renderer over vitaGL)
- Finding: the game thread only builds the frame's command list; a drawing thread (core 0 on the Vita) draws it, draws the overlay and swaps, with every renderer call behind one mutex that is the GL lock. What cost runs: (1) a per-frame `viewport_dimensions` query that took the lock put the two threads in lock-step: cache it outside the lock; (2) wait for the pacing slot WITHOUT the lock (so the game thread can register new art), then swap WITH it; (3) GL deletes from handles dropped on the game thread must be queued and done at the next frame start under the lock; (4) macOS: SDL won't swap off the thread that made the context current: make the context current on the drawing thread (CGL) and swap with `CGLFlushDrawable`; Vita: `vglSwapBuffers` from the drawing thread; (5) menus and screenshots drain the thread and draw on the main thread as before; (6) a panic in a frame stops the thread and drawing falls back.
- Evidence: Mac: main-thread render time 33 ms (lock-step, before the viewport cache) -> 1.5-1.8 ms; screenshots identical with the thread on and off (6/6, two levels; the "on" shots taken by the drawing thread); play, pause, resume and quit work in real time.
- Limits: never run on a Vita: whether vitaGL tolerates calls from two threads serialised by a lock is unproven on the device. The game thread runs at most one frame ahead (one extra frame of latency).

### FL-006 -- Level movies kept loaded never give their textures back
- Status: OBSERVED (real Vita). Fix (release a movie's textures when its level ends) not built.. Asset system: Flash (any runtime that caches textures for as long as their movie is loaded)
- Finding: a game that loads every level file at boot keeps all of them for the session, so each level's textures stay in VRAM after the level ends. Free VRAM ratchets down level by level and doesn't come back in the menu.
- Evidence: real Vita overlay, 2026-11-25: 64 -> 12 MB free during a level, still 12 MB back in the menu.
- Limits: games that unload their level movies are fine.

### FL-007 -- Ruffle's mouse picking: two cheap wins
- Status: EXPERIMENTAL (host, exact). Part of the build whose step time fell on the device (see Smooth 60 above).. Asset system: Flash on Ruffle
- Finding: (1) `MovieClip::mouse_pick_avm2` computed each clip's world bounds (a walk over its whole subtree) before checking for a drawing of its own; checking the drawing first and reusing the matrix it already had, and walking the matrix chain once instead of twice in `Graphic::hit_test_shape`, cut hit-testing by more than half. (2) Every tick ended with a second full mouse pick after the stream update; skip it when no ActionScript ran since the last pick began (an epoch counter bumped wherever AVM1/AVM2 code runs) and nothing is being dragged.
- Evidence: host: hit-test 0.59 -> 0.25 M instructions a frame; screenshots and traces identical. The second-pick skip only removed ~0.3 of 2 picks a frame in that game, because a UI tween timer ran script between the picks most ticks.
- Limits: none seen; the pick result is unchanged.

### FL-008 -- Per-object write counters let a native scan skip unchanged objects exactly
- Status: EXPERIMENTAL (host, exact). Asset system: Flash (AVM2); the idea applies to any VM with one slot-write function
- Finding: follow-up to EX-009. Give every script object a write counter, bumped in the one function that writes a slot and when its vtable changes. A native per-frame scan then caches, per entity, the values it derived, and reuses them only if the same entity is at that index and the counters of the entity and the two objects it reads haven't moved. Holding the objects keeps them alive, so identity can't be a reused address. Arrays not scanned for 30 frames are dropped, so a finished level's objects (and their art) aren't held.
- Evidence: host, identical screenshots and traces at every step: the scan's level went 2.26 -> 1.97 M instructions a frame; the whole pass (natives, hit-test, trims, this cache) took four levels from 3.66-4.63 to 1.97-2.56 M (-45 .. -52 %). After a level the eviction log shows every array let go, none kept.
- Limits: only for code whose inputs are all slots; anything read through getters needs its own proof.

### FL-009 -- Natives that replace game methods: check everything before the first side effect
- Status: EXPERIMENTAL (host, exact). Asset system: Flash (AVM2)
- Finding: a native stand-in for a game method is matched on the exact op stream of the compiled method (a fingerprint), and checks every precondition (classes, slot ids, value types, which override the receiver has) before its first side effect; on any mismatch the compiled ActionScript runs, so a fallback is always safe. Two details: an inherited protected field appears once per protected namespace, with the same slot id; and names a native looks up every frame should be made once per player, not per call (they were dozens of GC allocations a frame). Calls a native makes into built-in methods must pass the arguments the call would coerce to, including the AS3 defaults.
- Evidence: host: interning the names cut GC work 0.17 -> 0.11 M instructions a frame; the game-method natives took instructions off (the first one alone 0.6-0.8 M across four levels); screenshots and traces identical.
- Limits: tied to one game's bytes by design; the fingerprint keeps it from touching anything else.

### FL-010 -- AVM2 bytecode patches: two ways a prologue breaks
- Status: VERIFIED (host, reproducible). Asset system: Flash (AVM2 bytecode patching)
- Finding: (1) code inserted at the start of a method needs the method's `max_stack` raised by what it pushes, or Ruffle throws VerifyError #1023 at the first call. (2) A prologue runs before the method's own `getlocal0; pushscope`, so `findpropstrict` of an instance method finds nothing there: push `getlocal0` and call the method on it instead.
- Evidence: host (Ruffle), reproduced on two patches; the fixed save patch ran on the device (the other is on the card, unreported).
- Limits: Flash Player's verifier may word it differently; not checked.

### FL-011 -- Local saves for games whose progress lived on a dead web service: built, and it works on the device
- Status: VERIFIED (real Vita: written and restored). Asset system: Flash
- Finding: ENG-024 done. Hook the game's "get my scores" call to read a SharedObject: if it holds the progress structure, it becomes the game's own; otherwise the SharedObject takes the game's object. Both then point at ONE object, so the player's autosave (every 30 s, pause, exit) always writes the current state. Hook the "save score" call to `flush()` at once. A null SharedObject or an unexpected type skips the hook.
- Evidence: real Vita: the save file on the card held the finished level's record and unlock; a later session restored it and wrote it back. Host: a level finished, the player restarted, and the next level opened from the saved record.
- Limits: the game's progress has to live in one structure the load call fills.

### FL-012 -- Fast card loads make a loading-screen minigame flash by
- Status: EXPERIMENTAL (host; installed on the device, no owner report yet). Asset system: Flash (any game whose loading screen is content)
- Finding: an interactive preloader that covered a slow web load vanishes in under a second from a memory card. If people liked it, gate the exit on a minimum time with the loading bar following time instead of bytes, and let a button skip it once the files are in.
- Evidence: host: with no input the preloader stays ~12 s with the bar filling steadily; a skip press leaves within 20 frames.
- Limits: only where the owner wants the old screen back.

### FL-013 -- Widescreen Flash: the old 4:3 edge hides in more than bitmaps
- Status: OBSERVED (real Vita), fixes EXPERIMENTAL (host). Asset system: Flash
- Finding: after widening a game's bitmaps and backdrops, the old 4:3 edge still showed in: morph-shape wipes (DefineMorphShape tags 46/84) that are stage-wide; small shapes scaled up to cover the stage (fades, loading-screen panels); crops of a widened picture whose outlines stop at the old edge (a hover highlight that cuts off in a straight line); and colour matching that copies the original's edge vignette into the widened middle (dark seams where the old edges were).
- Evidence: real Vita screenshots showed the seams and the cut-off glow; each was fixed on the host (sides now fade with the middle; a brightness profile across both old edges is smooth).
- Limits: n/a

### FL-014 -- A second finger for single-pointer runtimes
- Status: EXPERIMENTAL (host). Asset system: Flash (any runtime with one mouse pointer)
- Finding: while a front finger is down, another finger's touch releases the held press where it is, moves the pointer to the tap and presses there; on the next game frame the tap is released and the pointer goes back under the first finger, which keeps hovering with the button up. Lifting the first finger afterwards sends no stray release.
- Evidence: host: the exact mouse-event sequence checked from the trace log, both arms pass.
- Limits: games that need two simultaneous presses can't be served.

### FL-015 -- Compressed replacement art keyed by the original's pixels (design)
- Status: THEORETICAL. Asset system: Flash on RuffleVita (any runtime that decodes the game's own pictures)
- Finding: to ship more upscaled art than VRAM allows, keep the game files unchanged and put DXT5 copies in a side file indexed by a hash of the ORIGINAL decoded pixels; the renderer hashes a picture of an indexed size at registration and uploads the compressed blocks instead, keeping the logical size so UVs stay right. DXT5 is 1 byte per pixel: upscaled sprites end up using less VRAM than the uncompressed originals.
- Evidence: none yet (Pillow writes DXT5; quality on faces and small detail untested).
- Limits: GT-020 applies (16-byte-aligned upload sources). No "smaller copies" (EX-011) or texture updates for these.

