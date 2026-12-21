# Zword macOS app (build repository)

This repository only contains build automation. It packages
[zword](https://github.com/sai2fast/zword) — the reverse-engineering engine
built for AI agents — as a clickable **Zword.app** for macOS, for both
Apple Silicon and Intel Macs.

- Source: `sai2fast/zword` at commit
  `1d2f55fbc66bf86f6896452122d0f94e26955190` (version 0.2.3), unmodified.
- License: Apache-2.0 (see the `LICENSE` and `NOTICES.md` inside the app).
- Builds run in GitHub Actions (`.github/workflows/macos-app.yml`) on a
  macOS runner with Rust 1.98.1, the version the project pins.
- The app bundle contains the desktop GUI (`zword-gui`) plus the
  `zword-mcp` engine and the `zword` command-line tool beside it, because
  the GUI looks for the engine next to itself.

## Download

Grab the latest build from the
[Releases](../../releases) page:

- **Apple Silicon** (M1/M2/M3/M4): `Zword-0.2.3-macos-arm64.zip`
- **Intel**: `Zword-0.2.3-macos-x86_64.zip`

Not sure which you have? Apple menu → **About This Mac**. "Chip: Apple M…"
means Apple Silicon; "Processor: Intel…" means Intel.

## Install (klik en klaar)

1. Download and unzip the zip for your Mac.
2. Drag **Zword.app** into your **Applications** folder.
3. First launch only: right-click (or Control-click) **Zword.app** →
   **Open** → **Open**. The app is ad-hoc signed and not notarized by
   Apple, so Gatekeeper warns once. After that first approval, a normal
   double-click works.

Minimum macOS version declared by the bundle: macOS 11 (Big Sur) or newer.

## Rebuilding

Pushing a change to `.github/workflows/macos-app.yml`, or running the
workflow manually via **Actions → Build Zword macOS app → Run workflow**,
rebuilds both architectures and updates the `v0.2.3-macos` release with
fresh zips and SHA256 checksums.
