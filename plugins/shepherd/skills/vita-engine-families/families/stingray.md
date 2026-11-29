# Autodesk Stingray / Bitsquid

Imported 2026-11-28 from the maintainers' notes across 14 ports, game-neutral, lightly edited. Statuses say where a result was seen
(real Vita / Vita3K / Mac / reading files); nothing since 2026-11-25 ran on a real Vita (the test unit was offline). Entries may
overlap; prefer the numbered VH / GT / TR / FA / EX / BN entries in `vita-knowledge` where both exist.

### STG-001 -- Stingray (2025+ storage layout): every data file is a chunked container; codec 3 is a raw LZ4 block
- Status: VERIFIED (reading files). Asset system: Autodesk Stingray / Bitsquid (native)
- Finding: each data file starts with the magic `DSAR` (u16 3, u16 1), then u32 chunk count, u32 header size (= 32 + 32 x count), u64 total, the 8 bytes `PADDING*`, then one 32-byte row per chunk: u64 uncompressed offset, u64 compressed offset, u32 uncompressed size, u32 compressed size, u8 codec, u8 flags, padding. Codec 0 = stored, codec 3 = a raw LZ4 block (no frame header), so a ~40-line pure LZ4 block decoder reads it; no key, no proprietary codec. The unwrapped data is the classic bundle format (magic `0xF0000011`). Compressed data starts 16-byte aligned.
- Evidence: reading files on the Mac: 4 files decoded whole (2,832 + 40 + 56 + 1 chunks), every chunk's output equal to its declared size and the offsets contiguous; 30 large archive headers parsed.
- Limits: older Stingray games ship the bundles bare (no container); other codec values may exist in other files.

### STG-002 -- Stingray bundle type ids are MurmurHash64A (seed 0) of the type name: hash a name list to label the type table
- Status: VERIFIED (reading files). Asset system: Autodesk Stingray / Bitsquid (native)
- Finding: a bundle's type table holds 64-bit ids; MurmurHash64A with seed 0 of plain names (`unit`, `texture`, `material`, `animation`, `bones`, `state_machine`, `physics`, `particles`, `prefab`, `level`, `wwise_bank`, `wwise_dep`, `wwise_stream`) reproduced every id seen, so a 60-name candidate list labels a whole bundle without any tool download. A 4-byte value equal to the LOW half of a type id at the start of a data region marks a per-file header, not a table.
- Evidence: reading files: 13 of 13 distinct ids resolved.
- Limits: file NAMES are hashed the same way; recovering them needs a name list (community lists exist; not used here).

### STG-003 -- An archive-of-archives index sits inside the container; big archives start mid-data
- Status: OBSERVED (row layout not yet decoded). Asset system: Autodesk Stingray / Bitsquid (2025+ layout)
- Finding: a small index file unwraps (same container) to a `DSAA` header (u16 1, u16 1, u32 size, u32 archive count, u32 bundle count) followed by rows; the large archives are concatenated bundle data, and only some begin with a bundle table. Find bundles through the index, never by scanning archives; never decode whole multi-GB archives on the host.
- Evidence: reading files: archive count and bundle count read from the header; 1 of 30 archives had a table at offset 0.
- Limits: the index row layout is still open.

### STG-004 -- FAILED: looking for bundle tables at offset 0 of each large archive
- Status: FAILED. Asset system: Autodesk Stingray / Bitsquid (2025+ layout)
- Finding: decoding only the first chunk of each large archive to find a bundle table there found one in 1 of 30; the rest start inside resource data. Use the index (previous entry).
- Evidence: reading files, 30 archives.
- Limits: none known.

### STG-005 -- Wwise streams in a Stingray bundle are plain RIFF/WAVE (.wem) in the stream part
- Status: THEORETICAL (decode not tried). Asset system: Autodesk Stingray / Bitsquid with Wwise
- Finding: the stream part of a sound bundle unwraps to `RIFF....WAVEfmt ` data, i.e. standard Wwise `.wem`, which vgmstream-class open decoders read; convert at pack time to a Vita-friendly format, no runtime Wwise needed.
- Evidence: reading files: header seen after unwrapping; codec not yet named.
- Limits: Wwise event logic (bank HIRC graph) is not used; a port writes its own small event map.

