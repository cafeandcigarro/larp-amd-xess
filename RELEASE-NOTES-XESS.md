# LarpCity v1.3.1-amd-rc.4 + Intel XeSS SR/FG (Community Build)

> **Unofficial experimental build.** No game files included; not endorsed by LarpCity, Intel, or the game publisher.

Based on [LarpCity v1.3.1-amd-rc.4](https://github.com/larpcity/larp) (commit `2554c234e05ef6e748407c03727e47ebd8eebe6f`), combining the AMD RC.4 baseline with Intel XeSS Super Resolution and XeSS Frame Generation ported from community work by [SousaTrashBin](https://github.com/SousaTrashBin/larp) and contributors.

## Release packages

- `larp-v1.3.1-amd-rc.4-XeSS-FULL.zip` — full Windows AMD installation.
- `larp-v1.3.1-amd-rc.4-XeSS-UPDATE.zip` — **only** for existing LarpCity v1.3.1-amd-rc.4 Windows AMD installations; back up first.
- `larp-v1.3.1-amd-rc.4-XeSS-source.zip` — corresponding Rust source.
- `larp-v1.3.1-amd-rc.4-XeSS-source.tar.gz` — corresponding Rust source, tar.gz.

**Important:** The release tag must point to the integrated XeSS source commit. The prepared source archives and the tagged GitHub source both contain the XeSS implementation. Verify all package checksums against [the release SHA-256 list](docs/RELEASE-SHA256SUMS.txt).

## Usage

1. Extract FULL, run `configure.cmd` and select your legally obtained game files.
2. Launch `series-s.cmd` for 8 GB GPUs, or the relevant alternate launcher.
3. Choose XeSS upscaling and/or XeSS frame generation using F10.
4. **Restart the emulator after enabling XeSS frame generation** to initialize its swapchain.

XeSS SR and FG 2x were tested on one Windows 11 machine with AMD Radeon RX 6650 XT 8 GB and 32 GB RAM. This is a limited functional test; broader hardware compatibility is not confirmed.

## Build and credits

Windows Rust 1.98.1: `cargo check -p larp-gpu --locked` and `cargo build --release -p larp --locked`. The XeSS source includes the RC.4 compatibility fix removing an obsolete `frame_ms` initialization. The FULL/UPDATE `larp.exe` (SHA-256 `bee0d81bef605c6e192e73238f913c131e7c1694bd2bdacb16344bca218bed4c`) matches the executable from the [successful previous Windows build](https://github.com/cafeandcigarro/larp-rc4-xess/actions/runs/48676072246). See the [new source-based build workflow](https://github.com/cafeandcigarro/larp-amd-xess/actions/workflows/xess-windows.yml) for validation on this fork.

Original project: LarpCity. XeSS community adaptation: SousaTrashBin and Thanos Larp references. XeSS SDK: Intel.

The project is GPL-3.0-or-later; keep GPL source availability and applicable third-party license notices. The included Intel XeSS runtime binaries are redistributed unmodified under the separate Intel Simplified Software License, reproduced at `Larp/bin/xess/LICENSE.txt`. Preserve the other applicable third-party notices and verify their terms before making the Release public.
