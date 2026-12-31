# Changelog

All notable changes to `psd_image` (`Blood-Libs/psd-image`) are documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **PSD (v1) & PSB (v2 Large Document) Parser (`reader.blood`, `types.blood`, `error.blood`):**
  - 26-byte `PsdHeader` validation (`"8BPS"`, version `1`/`2`, `1..=56` channels, `30,000`/`300,000` dimension bounds, depths `1`/`8`/`16`/`32`, all 8 color modes).
  - Zero-copy Color Mode Data slice and 768-byte planar Indexed RGB palette lookup (`indexed_palette_rgb`).
  - Zero-allocation `@derive(Copy)` `ResourceIter` over `"8BIM"` Image Resource blocks (`ResolutionInfo` `1005`, ICC Profile `1039`, Layer Group IDs `1026`, Slices `1050`).
  - Zero-allocation `@derive(Copy)` `LayerIter`, `LayerView`, `ChannelInfoIter`, and `"8BIM"`/`"8B64"` `AdditionalInfoIter` (`luni` UTF-16BE Unicode names with zero-alloc `name_utf8_into`, `lsct`/`lsdk` group section dividers, `lfx2`, `tySh`, `GlobalLayerMaskInfo`, and `Lr16`/`Lr32` fallback).
  - All 28 Photoshop `BlendMode` keys and Adobe spec layer flag helpers (`is_visible`, `is_hidden`, `transparency_protected`, `is_obsolete`, `is_clipped`).
- **Channel & Composite Decoders (`packbits.blood`, `reader.blood`):**
  - Zero-allocation PackBits RLE (`1`) and Raw (`0`) decoders (`decode_rgba_raw_rle_into`, `decode_layer_raw_rle_into`, `decode_rgba_into`, `decode_layer_rgba_into`, `decode_layer_bounds_rgba_into`) with single-pass 32-bit RGBA packing and off-canvas clipping.
  - Pure-Blood ZIP without prediction (`2`) and ZIP with horizontal delta prediction (`3`, 8/16/32-bit) via `std.compress.deflate`.
- **Zero-Allocation Layer Compositor (`composite.blood`):**
  - `flatten_layers_rgba_into` supporting Normal, Multiply, Screen, Overlay, Darken, Lighten, ColorBurn, LinearBurn, ColorDodge, LinearDodge, HardLight, SoftLight, Difference, Exclusion, Subtract, Divide, layer opacity, visibility, folder markers, and clipping masks.
- **Canonical Writer (`writer.blood`):**
  - `PsdWriter` generating spec-compliant multi-layer `.psd` (v1) and `.psb` (v2) documents with Raw, PackBits RLE, and ZIP compression, Image Resources, and `luni`/`lsct` metadata.
- **Verification & Purity:**
  - `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies, freestanding `wasm32-unknown-unknown` compatible.
  - `@budget(max_heap_allocs: 0)` proofs, `std.Tape` property round-trips, and zero-trap fuzzing in `psd_tests.blood` and `property_tests.blood`.
