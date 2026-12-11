# LarpCity v1.3.1-amd-rc.4 + Intel XeSS SR/FG (Community Build)

> **Unofficial experimental build.** No game files included; not endorsed by LarpCity, Intel, or the game publisher.

Based on [LarpCity v1.3.1-amd-rc.4](https://github.com/larpcity/larp) (commit `2554c234e05ef6e748407c03727e47ebd8eebe6f`), combining the AMD RC.4 baseline with Intel XeSS Super Resolution and XeSS Frame Generation ported from community work by [SousaTrashBin](https://github.com/SousaTrashBin/larp) and contributors.

## Downloads (to attach to the first GitHub Release)

- `larp-v1.3.1-amd-rc.4-XeSS-FULL.zip` — full Windows AMD installation.
- `larp-v1.3.1-amd-rc.4-XeSS-UPDATE.zip` — **only** for existing LarpCity v1.3.1-amd-rc.4 Windows AMD installations; back up first.
- `larp-v1.3.1-amd-rc.4-XeSS-source.zip` — corresponding Rust source.
- `larp-v1.3.1-amd-rc.4-XeSS-source.tar.gz` — corresponding Rust source, tar.gz.

**Important:** GitHub's automatic source archives will reflect the tagged repository commit; tag only after the XeSS-modified source is fully committed.

## Usage

1. Extract FULL, run `configure.cmd` and select your legally obtained game files.
2. Launch `series-s.cmd` for 8 GB GPUs, or the relevant alternate launcher.
3. Choose XeSS upscaling and/or XeSS frame generation using F10.
4. **Restart the emulator after enabling XeSS frame generation** to initialize its swapchain.

Tested on Windows 11 / AMD Radeon RX 6650 XT 8 GB; broader compatibility is not confirmed.

## Build and credits

Windows Rust 1.98.1: `cargo check -p larp-gpu --locked` and `cargo build --release -p larp --locked`. The source archives incorporate the RC.4 compatibility fix removing an obsolete `frame_ms` initialization.

Original project: LarpCity. XeSS community adaptation: SousaTrashBin and Thanos Larp references. XeSS SDK: Intel.

The project is GPL-3.0-or-later; keep GPL source availability and applicable third-party license notices. **Review redistributability of all bundled third-party binaries before publishing the FULL package.**
