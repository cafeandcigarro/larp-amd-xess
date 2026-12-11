# Intel XeSS community build — AMD RC.4

> **Unofficial and experimental.** This is a community integration, not an official LarpCity or Intel release. No game files or assets are included.

## Scope

This branch targets LarpCity **v1.3.1-amd-rc.4** and integrates Intel XeSS Super Resolution (SR) and XeSS Frame Generation (FG). It retains the AMD RC.4 baseline, including its existing graphics and streaming changes.

**Development status:** The XeSS-enhanced source still needs to be fully committed into this branch and validated here. Do not treat the presence of this document or the workflow as proof that the current branch can already build XeSS.

## Development and validation history

During preparation of the XeSS port:

- A Windows 2022 GitHub Actions job using **Rust 1.98.1** successfully ran `cargo check -p larp-gpu --locked` and `cargo build --release -p larp --locked` on **11 December 2026** using a separate experimental source ZIP.
- An RC.4 interface mismatch was addressed by removing the obsolete `frame_ms: f32_at(0x190),` initializer from the `Dispatched` construction in `crates/larp-gpu/src/xess.rs`. **This fix is already incorporated in the prepared XeSS source archive; do not reapply it blindly.**
- The resulting experimental build was reported to run XeSS SR and XeSS FG 2x on one Windows 11 PC with an **AMD Radeon RX 6650 XT (8 GB)** and **32 GB DDR4 RAM**.
- XeSS FG may require a full emulator restart after first enabling it through F10 so the presentation/swapchain path is initialized at startup.

These observations are limited to one machine and one previous experimental build. They do **not** establish broader hardware compatibility, stability, visual quality, or reproducibility of the branch's current source.

## Building the integrated source

Once the XeSS implementation has been committed (including `crates/larp-gpu/src/xess.rs` and `crates/larp-gpu/src/xefg.rs`), use Windows with the MSVC Rust toolchain:

```powershell
cargo check -p larp-gpu --locked
cargo build --release -p larp --locked
```

See [XeSS Windows validation workflow](../.github/workflows/xess-windows.yml) for the automated source-based build. Unlike the earlier experimental repository, this workflow uses **checked-out source files** rather than extracting a source ZIP and patching it during CI.

A successful compilation confirms a build, not full in-game functionality. Match any published binary with the correct tagged source commit, and test the release artifact itself before publishing.

## Setup and troubleshooting

1. Back up your existing LARP installation and settings. Prefer the matching AMD RC.4 FULL release; do not mix arbitrary binaries from unrelated versions.
2. Use legally obtained game files and follow the usual `configure.cmd` setup.
3. Select XeSS SR and/or XeSS FG through F10 if the build presents these options. Restart the emulator after enabling FG if it does not activate immediately.
4. Keep required XeSS runtime components together as a mutually compatible set. Runtime binaries have their own licensing and redistribution conditions.
5. If investigating XeSS SR independently, disable FG first. If troubleshooting performance or image quality, compare the same upscaler modes, internal resolution, and hardware conditions.
6. If problems persist, restore the original `larp.exe` and review `logs/play.log`. Do not upload game assets, personal paths, or private files to issue reports.

## Distribution and attribution

- **[LarpCity](https://github.com/larpcity/larp)** — upstream LARP emulator and AMD RC.4 base.
- **[SousaTrashBin LARP fork](https://github.com/SousaTrashBin/larp)** — community XeSS integration reference.
- **Thanos Larp** — an XeSS SR/FG source adaptation reference.
- **[Intel XeSS SDK](https://github.com/intel/xess)** — Intel XeSS technology and runtime components.

Respect the upstream **GPL-3.0-or-later** source licensing and all applicable third-party notices. Before distributing an executable package containing proprietary XeSS DLLs or other third-party binaries, check their individual redistribution terms. This project is not affiliated with or endorsed by the projects named above.
