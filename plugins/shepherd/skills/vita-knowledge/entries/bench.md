# Bench (BN) -- the Mac + Vita3K test bench

Facts about testing Vita builds on a Mac with the Vita3K emulator, gathered from several ports at once (Unity, Unreal 4, Source 2,
Respawn's Source-derived engine, native recompilation, Flash). Vita3K is a smoke bench, never a judge: a result here says "it boots, it
runs, it draws something sensible", not "it is fast" or "it looks right on a Vita". Labels: "VERIFIED in Vita3K" = reproduced with a
named check in the emulator; the device verdict is still open unless the entry says so.

Source for all entries below: maintainers (several ports, Mac host, Vita3K 0.2.x Mac builds, 2026-11), unless noted.

### BN-001 -- Vita3K is a smoke bench, never a judge
- Status: OBSERVED (several ports since 2026-11-25; it caught real install bugs). Category: process.
- How: install the build fresh from the release zip alone onto an empty virtual card, start every app to its main menu, watch memory for a
  few minutes, take shots at fixed frames and compare them with the previous build's shots in the same emulator (its own artifacts cancel
  out). Label every result "Vita3K".
- Evidence: it caught files no release zip carried and stale modules from an older staged set; another port's first run caught two
  real-Vita-relevant bugs the Mac build never showed (geometry indexing, uncompressed textures).
- Limits: speed is the Mac's (60 fps where the Vita draws a fraction of that); it does not enforce Vita memory limits; its GPU translation
  differs (blend modes, texture noise), so a look seen only in Vita3K is a "check on the Vita" flag, never a verdict.

### BN-002 -- Some Vita3K builds ignore the VPK on the command line
- Status: EXPERIMENTAL (Mac build of Vita3K 0.2.1, June 2026). Category: bench / install.
- Problem: passing a VPK path does not install it (no "Installing archive from CLI" line).
- Fix: read TITLE_ID from the VPK's `sce_sys/param.sfo`, unzip the VPK into `<pref-path>/ux0/app/<TITLE_ID>/`, start it with
  `Vita3K -r <TITLE_ID>`. In a portable Vita3K copy the card is nested under `portable/fs/` (`portable/fs/ux0`, firmware in
  `portable/fs/os0`).

### BN-003 -- vitaGL's start-up splash opens a second GPU context, which Vita3K refuses
- Status: VERIFIED in Vita3K (binary check + boot-to-frame, 2026-11-28); device run pending. Category: bench / GPU.
- Problem: vitaGL's splash thread drives sceGxm during `vglInit`. Vita3K allows one GXM context and returns ALREADY_INITIALIZED for a second;
  the splash then runs on a null context and the host crashes (signature: a host fault at address 0x78 a few seconds after launch). This
  blocks every visual Vita3K run.
- Fix: link with `-Wl,--wrap=invoke_splashscreen` and a no-op `__wrap_invoke_splashscreen`. `invoke_splashscreen` is the splash's single
  entry, called only from `vglInit`'s internal path, so the wrap removes it with no vitaGL rebuild. Check in the linked ELF: the sole caller
  branches to the wrap and the real splash has no call sites left. With the wrap, `vglInit` succeeds and the first frame renders at
  960x544; without it the same app faults at `vglInit`.
- Note: an earlier belief that the wrap "never takes" on the stock VitaSDK vitaGL was a misdiagnosis. `no_vgl_splash` is not compiled into
  every vitaGL build, and sharing the context only delays the splash thread's own fault. On a real Vita the splash only draws a logo, but
  disabling it gives a cleaner boot there too.

### BN-004 -- Two Vita3K bugs a JIT hits (patches belong upstream)
- Status: EXPERIMENTAL (found and patched in a local Vita3K build). Category: bench / runtime.
- Problem: (1) freeing a ForVM memory block erased the wrong container entry and returned the wrong size, crashing the host when a JIT
  probe frees its blocks; (2) syncing the VM domain flushed only the calling thread's recompiler cache, so a JIT writing code on one thread
  left other threads running stale code (an abort about 50 s in). Real Vitas are not affected.
- Limits: Vita3K is GPL-2.0, so the patches go to Vita3K upstream, not into Shepherd as code. A port with a JIT needs a patched build until
  then.

### BN-005 -- The runtime shader compiler in Vita3K: where it goes and what a missing one looks like
- Status: VERIFIED (the module loads in Vita3K from the owner's own copy). Category: bench / GPU. See GT-006.
- How: apps that compile shaders at run time need Sony's shader compiler module in `ur0:data/` on the virtual card too (in a portable copy,
  `portable/fs/ur0/data/`). Extract it from your own Vita; never download or share it.
- Symptom when missing: a plain clear still boots, but the first draw that compiles a shader faults the host (EXC_BAD_ACCESS).

### BN-006 -- Run the bench silent, with High accuracy on
- Status: OBSERVED. Category: process.
- How: Vita3K audio volume 0 and `SDL_AUDIO_DRIVER=dummy` in the environment; `high-accuracy: true` in the config (Settings > GPU > High
  accuracy: runs apps better at almost no cost; needs a restart, so change it between runs). Shots taken before the switch are not a fair
  baseline. Set `warn-missing-firmware: false` if your apps don't use the system fonts, or the firmware pop-up holds every scripted run.
- Several bench runs at once: give each project its own Vita3K copy, card and config, and check the host's free memory before each heavy
  job (several emulator copies plus converters can exhaust a 24 GB Mac).

### BN-007 -- Vita3K crashes in its own shutdown: end bench runs with SIGKILL on your own PID
- Status: OBSERVED (four identical host crash reports from three Vita3K copies). Category: bench.
- Problem: when an app closes, Vita3K tears the emulated process down (`kernel.process_exit()`) before destroying the GXM contexts, which
  still read emulated memory: EXC_BAD_ACCESS in the guest range and a crash dialog. It is not the app.
- How: collect logs and shots, then end the run with SIGKILL on that Vita3K's own PID (never by name: it would hit other instances). A test
  that needs the app to exit by itself will be followed by this crash: check that the log shows the app's own exit first.
- Fix (upstream, not done): destroy the GXM contexts and render targets before `process_exit()`.

### BN-008 -- SIGKILL loses files the app wrote to the virtual card
- Status: OBSERVED (2026-11-28). Category: bench.
- Problem: Vita3K flushes the app's host-side file writes only at its own shutdown, so a SIGKILL'd run (BN-007) can leave a log or
  black-box file on the card empty.
- Fix: mirror the app's log to the console (`sceClibPrintf`) and read it from Vita3K's own output.

### BN-009 -- Vita3K on a Mac garbles very heavy frames while each mesh alone is fine
- Status: OBSERVED in Vita3K by four ports on different content (Unity IL2CPP, Unreal 4, Source 2, Respawn's engine). Device unknown.
  Category: bench / GPU.
- Problem: a frame of roughly 166K+ triangles over ~200 draws rendered as exploding geometry, yet every mesh drew correctly alone and the
  same pack drew pixel-correct on the Mac GL build. Unchanged by raising every sceGxm / vitaGL buffer and by every vertex/index path. An
  effective ceiling sits near ~300K triangles a frame.
- Fix (content side, which the Vita needs anyway): a per-frame triangle budget (nearest first, ~280K kept one dense map clean at 61 fps
  in Vita3K), precomputed visibility, LODs, decimation.

### BN-010 -- Compressed and mipmapped textures in Vita3K are not a device preview
- Status: OBSERVED in Vita3K by several ports. Category: bench / GPU.
- Problem: DXT1/BC1 textures (level 0 only) draw mostly black in Vita3K; mip chains show stripes / block noise or the wrong small level;
  an RGBA level above 0 given to `glTexImage2D` is not used.
- How: ship DXT for the device (8x smaller than RGBA, ~1-3/255 error from a simple encoder) and keep an uncompressed RGBA build for the
  Vita3K dev loop. Treat texture looks seen only in Vita3K as "check on the Vita".
- Related: binding one base texture per draw uploaded and drew 163 textures with no host blit crash (Mac / MoltenVK); stage big GL uploads
  chunk by chunk so vitaGL's RAM pool is not exhausted (`vglMalloc` returning NULL).
