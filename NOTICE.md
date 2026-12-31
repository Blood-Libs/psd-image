# NOTICE

`psd_image` (`Blood-Libs/psd-image`) is an independent, clean-room pure Blood implementation of
the Adobe Photoshop `.psd` (v1) and `.psb` (v2 Large Document) binary image codec, featuring
zero-allocation streaming views, reusable-buffer Raw / PackBits RLE / ZIP channel decoders, a
zero-allocation layer compositor, and a canonical round-trip writer.

## Upstream Reference Studied

- **Project:** `chinedufn/psd` (crate `psd` `0.3.5`)
  - **Repository:** <https://github.com/chinedufn/psd>
  - **Commit SHAs studied:** `b3b01f0d8c86d4a1f202f5fae0a57587fac15037` (crate `psd 0.3.5` on crates.io) and `28357a29414f940b6272b71831b3273f57f267bd` (trunk PR #56 fixing layer visibility flag bit 1 inversion)
  - **Original Author:** Chinedu Francis Nwafili
  - **Original License:** `MIT OR Apache-2.0`

## Specifications Implemented

- **Adobe Photoshop File Formats Specification (PSD v1 & PSB v2 Large Document Format):**
  - 26-byte File Header (`"8BPS"`, version `1`/`2`, `1..=56` channels, dimensions up to `30,000` PSD / `300,000` PSB, depths `1`/`8`/`16`/`32`, color modes Bitmap/Grayscale/Indexed/RGB/CMYK/Multichannel/Duotone/Lab).
  - Color Mode Data section (768-byte planar Indexed RGB palette and Duotone data).
  - Image Resources section (`"8BIM"` blocks, 2-byte aligned Pascal names and payloads, ResolutionInfo `1005`, ICC Profile `1039`, Layer Group IDs `1026`, Slices `1050`).
  - Layer and Mask Information section (4-byte PSD / 8-byte PSB lengths, signed `i16` layer count, Layer Records, 6B PSD / 10B PSB `ChannelInfo`, all 28 blend modes, flags, 4-byte aligned Pascal names, `"8BIM"`/`"8B64"` Additional Layer Information including `luni`, `lsct`/`lsdk`, `lfx2`, `tySh`, Global Layer Mask Info, and `Lr16`/`Lr32` fallback).
  - Planar Image Data and Layer Channel compression: Raw (`0`), PackBits RLE (`1` with `u16` BE PSD / `u32` BE PSB scanline byte counts), ZIP without prediction (`2`), and ZIP with horizontal prediction (`3` for 8-bit, 16-bit BE, and 32-bit float byte-plane shuffling).
  - W3C Compositing Level 1 / Photoshop alpha-over compositing, separable blend modes, opacity, visibility, and clipping masks.

This repository contains no code copied verbatim from any upstream Rust crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the MIT License
(see `LICENSE`).
