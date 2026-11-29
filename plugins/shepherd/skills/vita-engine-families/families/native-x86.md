# Native recompilation of 32-bit x86 PC games

Imported 2026-11-28 from the maintainers' notes across 14 ports, game-neutral, lightly edited. Statuses say where a result was seen
(real Vita / Vita3K / Mac / reading files); nothing since 2026-11-25 ran on a real Vita (the test unit was offline). Entries may
overlap; prefer the numbered VH / GT / TR / FA / EX / BN entries in `vita-knowledge` where both exist.

### X86-001 -- Recompiled x86: the speed comes from liveness and registers as locals, not -O2
- Status: EXPERIMENTAL (Mac / vlx timings; the Vita is ~20-40x slower). Asset system: native recompilation
- Finding: Lifting x86 to C, the biggest wins were (1) dropping flag and temporary writes nothing reads (whole-program liveness: ~30% of ops), (2) keeping each function's registers as C locals (loaded at entry / after calls, stored before calls, jumps out and returns, only what the function writes) so the compiler keeps them in host registers -- one frame 0.615 -> 0.330 ms, (3) inlining the float-to-int helper at its call sites, (4) engine / COM calls through per-method handler tables and cached ids instead of name compares. -O2 instead of -O1 for the lifted code gained ~2%.
- Evidence: Mac profiles (`sample`), each step with the game's engine-call log byte-identical over 4,000 frames, and the Vita build under vlx identical.
- Limits: indirect calls must follow the calling convention (no flags across them); jump-table data decoded as code by the disassembler reads flags at its "entry" and must be excluded.

### X86-002 -- Double-sided parts made of back-to-back triangles need back-face culling, or the Vita shows the dark side
- Status: EXPERIMENTAL (Mac + Vita3K). Asset system: native recompilation (any port re-drawing a Direct3D-era game through vitaGL)
- Finding: Older engines often model a thin double-sided part (fins, tails, fences) as two back-to-back triangles with opposite normals and rely on back-face culling to show the one facing the camera. Drawn with culling off, both pass and the depth tie decides: desktop GL showed the lit twin, the Vita's GPU path (in Vita3K) the unlit one -- solid black shapes wider than the part, reading as a warped model. Cull back faces as the original did; nothing else disappears.
- Evidence: Mac vs Vita3K, the same frames (engine-call counts equal): black fins in Vita3K only; unlit, the fins were right; with culling the Vita3K frames match the Mac. Whole levels, culling on vs off: 5-211 pixels differ a frame.
- Limits: only for meshes whose winding is consistent; check each model's winding against its normals first (here all were, but for a few single triangles that the original culled the same way).

