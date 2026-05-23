# Hire3s Desktop

Public release artifacts for [Hire3s](https://github.com/EddyFromPoker/hire3s) — the desktop app for AI-powered job hunting + real-time interview copilot.

The source repository (`EddyFromPoker/hire3s`) is private. This repository hosts the built installers (`.dmg`, `.msi`, `.AppImage`) attached to GitHub Releases so users can download them directly without needing access to the source.

## Installing

Grab the latest release for your platform from the [Releases page](https://github.com/EddyFromPoker/hire3s-desktop/releases/latest):

- **macOS** — `Hire3s_<version>_aarch64.dmg` (Apple Silicon) or `Hire3s_<version>_x64.dmg` (Intel)
- **Windows** — `Hire3s_<version>_x64-setup.msi`
- **Linux** — `Hire3s_<version>_amd64.AppImage` or `.deb`

The macOS builds are currently unsigned — first launch may require right-clicking the `.app` and choosing "Open" to bypass Gatekeeper.

## Versioning

Releases follow semver (e.g., `v0.1.0`, `v0.2.0`, `v1.0.0`). The source repo's `scripts/release.sh patch|minor|major` automates version bumping + CI artifact upload.

## What's inside

Hire3s is a Tauri 2 desktop app combining:

- **Job Hunter** — automated CV-matched job discovery across multiple sources
- **Interview Mode** — real-time AI copilot during live interviews (push-to-talk, phone-paired QR view, multi-CLI provider support)
- **Free + Quiet tiers** — free baseline with a paid Quiet subscription unlocking unlimited use

See the source repo for full feature documentation.

## Related

- Source: [`EddyFromPoker/hire3s`](https://github.com/EddyFromPoker/hire3s) (private)
- Sibling app: [`EddyFromPoker/work3s`](https://github.com/EddyFromPoker/work3s) (shared Firebase/Stripe infrastructure)
