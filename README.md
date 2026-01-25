# Ship Studio Releases

This repository hosts release artifacts for [Ship Studio](https://github.com/ship-studio/ship-studio)'s auto-updater.

## Contents

Each release contains:
- `latest.json` - Version manifest for the auto-updater
- `ShipStudio_darwin-aarch64.app.tar.gz` - macOS ARM64 (Apple Silicon) update
- `ShipStudio_darwin-x86_64.app.tar.gz` - macOS Intel update

## Why a Separate Repo?

The main Ship Studio repository is private to protect source code. This public repository allows the auto-updater to download updates without exposing the source.

## For Users

You don't need to interact with this repository directly. Ship Studio will automatically check for updates and download them from here.

## For Developers

See the main repository's `RELEASING.md` for release instructions.
