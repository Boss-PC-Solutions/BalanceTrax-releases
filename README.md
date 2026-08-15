# BalanceTrax — Releases

Official download location for **BalanceTrax**, a desktop cash-flow forecaster for Windows and macOS.

This repository hosts **built release binaries only**. The application source is maintained in a
private repository.

> **Status: pre-release.** No stable version has shipped yet. Any releases listed here are test or
> pre-release builds and are not intended for day-to-day use.

## Download

Grab the latest build from the [**Releases**](https://github.com/Boss-PC-Solutions/BalanceTrax-releases/releases/latest) page.

| File | Platform |
|------|----------|
| `BalanceTrax-vX.Y.Z-win-x64.msi` | Windows 10/11 (x64) — per-user installer, no admin required |
| `BalanceTrax-vX.Y.Z-osx-arm64.zip` | macOS on Apple Silicon |

No .NET runtime installation is required — everything needed to run is bundled.

## Install

### Windows

1. Download `BalanceTrax-vX.Y.Z-win-x64.msi` from the latest release.
2. Run the installer — BalanceTrax is added to your Start Menu. It installs per-user, so no
   administrator prompt appears.
3. If Windows SmartScreen appears, click **More info → Run anyway**. The app is not yet code-signed.
4. On first launch the app creates your encrypted database and walks you through setup.

### macOS

1. Download `BalanceTrax-vX.Y.Z-osx-arm64.zip` from the latest release and unzip it.
2. Drag `BalanceTrax.app` to your Applications folder.
3. **Right-click the app and choose Open**, then confirm. The build is not signed or notarized, so
   Gatekeeper shows an "unidentified developer" warning on first launch — double-clicking will simply
   refuse to open it. You only need to do this once.
4. On first launch the app creates your encrypted database and walks you through setup.

Apple Silicon only. There is no Intel (x64) macOS build.

## About BalanceTrax

BalanceTrax answers one question: **will there be enough in the account on the 15th?**

It projects your account balance forward week by week from the bills and income you already know
about, then reconciles each week against your real bank balance as it passes, so the forecast stays
honest without re-entering anything.

Your data stays on your machine in an encrypted database. **It never asks for bank credentials** —
that is a product principle, not a limitation to be lifted later.

## License & Support

Built binaries are provided as-is. For issues or questions, please open an issue on this repository.
