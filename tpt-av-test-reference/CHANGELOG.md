# Changelog

All notable changes to `tpt-av-test-reference` are documented in this file.

## [Unreleased]

### Changed

- `ffmpeg::decode_to_f32le` no longer passes `-ac <channels>`; it decodes at
  the native channel layout and pins only the sample rate. The `channels`
  argument is ignored (kept for API compatibility). Callers verify channel
  counts via output length.
- `image` dependency pinned to `>=0.25, <0.25.8` for the Rust 1.75 MSRV.

### Fixed

- Multichannel reference decodes are no longer folded or zeroed by a forced
  channel-layout conversion, so references for 7.1(wide) and 3.0 streams match
  the decoders' output.

## [0.1.0] — 2026-09-21

Initial release.

- FFmpeg CLI subprocess wrapper (`ffmpeg`): spawn, stream raw PCM over stdout.
- Bit-exact PCM comparison with float epsilon (`audio::assert_bit_exact_vs_ffmpeg`).
- Pixel-exact frame comparison with first-diff reporting (`image::assert_frame_exact`).
- PSNR/SSIM image comparison (`image::assert_image_similar`).
- libsndfile/sox/ffprobe CLI wrapper (`libsndfile`).
- Official WAV, FLAC, Opus, and ITU-T H.264 conformance vectors, plus
  reference compositor images, tracked via Git LFS in `tpt-av-test-vectors`.
