# Changelog

All notable changes to this project are documented in this file.

## [Unreleased]

### Changed

- **`tpt-av-test-reference`**: `ffmpeg::decode_to_f32le` no longer passes
  `-ac <channels>` to FFmpeg. `-ac` folds non-default channel layouts (e.g. a
  7.1(wide) PCE stream's front-of-center pair, or a 3.0 stream's channels),
  which corrupted the multichannel conformance references. The decode now uses
  the decoder's native layout and pins only the sample rate. The `channels`
  argument is kept for API compatibility but is no longer used; check channel
  counts via output length.
- The `image` workspace dependency is pinned to `>=0.25, <0.25.8` to keep the
  Rust 1.75 MSRV. Newer releases pull in `moxcms` → `pxfm`, which requires
  Rust 1.85.
- The consumer template manifest is now `templates/consumer-crate/Cargo.toml.liquid`,
  so cargo no longer parses it as a workspace member.
- `tpt-visual` is wired to `reference::assert_frame_exact` (golden-frame
  tests in `tpt-av-visual-effects`). This closes the item deferred in 0.1.0.

### Fixed

- **`deny.toml`**: `unmaintained = "warn"` and the removed `vulnerability` key
  are replaced with `unmaintained = "all"`. `Unicode-3.0` is allowed (used by
  `unicode-ident`).
- **CI**: `cargo deny` runs from a pinned cargo-deny 0.21.0 install rather than
  `cargo-deny-action`, whose bundled cargo-deny cannot parse newer advisories.
- **CI**: `cargo generate-lockfile` runs before `cargo audit`, since `Cargo.lock`
  is gitignored and `audit-check` needs one.
- **CI**: the GitHub Pages site is enabled on first deploy (`configure-pages`
  `enablement: true`).
- **`tpt-av-test-fuzz`**: the `fuzz/` target crate declares its own `[workspace]`,
  so `cargo fuzz` no longer fails with a workspace mismatch.

## [0.1.0] — 2026-09-21

Initial release. Five workspace crates providing centralized conformance,
fuzzing, and benchmarking infrastructure for the TPT AV Stack:

- **`tpt-av-test-reference`** — FFmpeg/libsndfile subprocess wrapper;
  bit-exact PCM comparison (`assert_bit_exact_vs_ffmpeg`), pixel-exact frame
  comparison (`assert_frame_exact`), and PSNR/SSIM image comparison
  (`assert_image_similar`). Ships with official WAV, FLAC, Opus, and ITU-T
  H.264 conformance vectors plus reference compositor images, tracked via
  Git LFS.
- **`tpt-av-test-fuzz`** — generic parser-fuzzing macros
  (`fuzz_parser_never_panics!`), CRDT commutativity/idempotency proptests
  (`assert_crdt_commutative`), deterministic seed management, and a
  regression corpus of known-bad inputs re-run on every CI build.
- **`tpt-av-test-benchmark`** — a custom global allocator that flags heap
  allocations inside simulated audio callbacks, microsecond-precision
  timing, and the `assert_real_time_safe!` / `#[bench_real_time]` gates
  wired into CI to fail on any detected allocation.
- **`tpt-av-test-mock`** — `MockMidiDevice`, `MockAudioDevice`,
  `MockNetworkTransport`, and an in-memory virtual filesystem, so downstream
  CI never needs physical hardware or a network.
- **`tpt-av-test-macros`** — procedural macros backing the benchmark
  harness.

Wired as a `dev-dependency` into `tpt-cadence`, `tpt-audio`, `tpt-av-sync`,
and `tpt-av-control`; `tpt-visual` wiring is tracked separately pending its
GPU toolchain setup.

CI enforces `cargo test`, `cargo bench` (real-time safety gate), and
`cargo deny check` (pure MIT OR Apache-2.0 dependency graph, no
GPL/LGPL/AGPL/MPL) on every PR.
