# DdsNibbleBerth

[配布ZIPをダウンロード](./DdsNibbleBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

**Exact reversible storage expansion for legacy A4R4G4B4 DDS textures.**

Legacy DirectDraw surfaces store four unsigned normalized 4-bit codes in each little-endian 16-bit word. Some readers support A8R8G8B8 but not A4R4G4B4. Express every channel using eight bits by replicating its nibble, including RGB under zero alpha. This is mathematically exact for normalized codes: for every integer c from 0 to 15, c/15 = (17c)/255. No interpolation, alpha reassociation, gamma transform, mip generation, or compression.

A compact receipt records hashes, offsets, lengths and dimensions of each original and converted mip level. Reverse transformation checks every eight-bit channel is on the original 16-point grid, restores the original bit packing and header, and verifies the receipt and full original hash.

## Use (Python 3.9+, standard library only)
~~~sh
python3 dds_nibble_berth.py audit packed.dds
python3 dds_nibble_berth.py normalize packed.dds new-output
python3 dds_nibble_berth.py restore new-output/candidate.dds new-output/receipt.json restored.dds
~~~
PASS means the supported storage invariants and reverse check hold. HOLD (exit 2) avoids producing a candidate. New directories/files only; source never overwritten. No internet or input execution.

## Scope
- Legacy 128-byte DDS header, single 2D texture, tight uncompressed rows, no special caps/reserved fields. A4R4G4B4 mask declaration RGBA 16-bit R=0xF00 G=0xF0 B=0xF A=0xF000, canonical flag fields.
- Output A8R8G8B8 legacy layout (bytes B,G,R,A), masks 0xFF0000, 0xFF00, 0xFF, 0xFF000000.
- Single-level or canonical flagged partial/full mip chain. The width/height halves toward 1 each level; no regeneration or reorder. Each level's payload length and total file length must be exactly consistent.
- Only pitch, bitcount, and four masks are changed in the header; every other field remains byte-identical. Exact inverse requires the matching receipt. No original pixel copy in receipt.
- Dimensions ≤16,384 each, aggregate pixel count ≤4,194,304, file cap 32 MiB. Unknown mask patterns, FourCC/DX10, compressed formats, arrays/cubemaps/volumes, inconsistent mip flags/count, nonzero reserved fields, padded rows, extra/truncated payload, unsupported or over-limit formats are HOLD.

The legacy header does not explicitly identify all color-space or alpha-association intentions. Code equivalence is exact under the same UNORM and alpha interpretation; do not change that interpretation downstream. This is not a claim of identical rendering, GPU sampling, or compatibility with every application, nor a tool for physical/calibrated measurements. A receipt's hash association is an integrity check, not an authenticated signature.

## Existing alternatives
Microsoft DirectXTex (texconv and DDS legacy load flags) already supports conversion from 16-bit formats. Pillow decodes both formats in the measured version. This project focuses on verifiable reversible header/level storage and strict refusal of ambiguity, not replacing generic converters. DdsMipBerth extracts existing BC mip/face/array content; DdsPitchBerth normalizes padded BGR24 rows; this changes exact four-channel depth and preserves all existing tight mip samples.

## Verification
- Independent construction-first oracle: 1,222 textures, 3,761 existing mip levels, 789,210 pixels, all 65,536 possible packed words, 57,495 zero-alpha pixels, 1,734,836 original bytes restored exactly; 54 conversion and 26 restore HOLD tests.
- Ordinary synthetic preflight: Pillow supported both formats and returned matching RGBA codes; FFmpeg 7.1.6 did not support the packed format and was not re-tested with that input. Normal 32-bit DDS produced the expected bytes.
- 20 normal candidate/reference chains, 52 levels in total. Native Pillow 13.0.0 and FFmpeg 7.1.6-0+deb13u1 each read 104 candidate/reference images (10,594 pixels) with exact RGBA8 bytes. Top-level read from complete chains, remaining levels read in normal standalone DDS files assembled from actual converted level bytes, compared to independently generated level references. Not a claim that these APIs loaded a complete mip chain natively. Godot 4.8 Image.load_from_file declined the first normal DDS in its independent chain test; stopped without re-input and excluded from successes. No other loading path tested.
- CLI smoke: six audit/normalize/restore/overwrite checks.

All assets synthetic, static, no audio or external resources. See docs/verification.md and docs/sources.md. Native replay needs Pillow and FFmpeg already installed; original packed/HOLD examples are not native replay inputs.
~~~sh
sh tests/verify_release.sh replay
~~~
Core oracle only (no extra dependencies):
~~~sh
python3 tests/oracle.py oracle-fresh
~~~
Recorded evidence includes tested native version strings and matches exactly in the verified environment; another version may change evidence even with pixel-equivalent results.

MIT License.
