# PushPlay releases

Builds of [PushPlay](https://pushplay.gg), a controller-first game launcher for Steam Deck.
Push code. Press play.

**Install or update** on a Steam Deck (Desktop Mode → Konsole):

```sh
curl -fsSL https://pushplay.gg/install | bash
```

That downloads the latest AppImage from this repo's [releases](../../releases/latest) to `~/Applications` and adds it to Steam. After that, PushPlay updates itself.

Prefer to install by hand? See [pushplay.gg/download](https://pushplay.gg/download).

Want to make games for it? Start with the [games template](https://github.com/Visual-Zone-Development/pushplay-games).

## How releases are made

This repo holds the releases and the workflow that builds them (`.github/workflows/release.yml`). The launcher's source is private; the workflow checks it out with a read-only token from the "pushplay-releases build" GitHub App (installed on the source repo only), builds the Linux AppImage, the Windows installer and the macOS dmgs, signs each one and publishes them here as one release. Every build carries a signature (`.minisig`) that installed copies check before they update.

`release-request.json` is how a release is asked for without pressing a button: a change to it pushed on a `claude/**` branch starts a build of the source branch it names. Pull requests never start a build.

The App's private key and the update signing key are set up once with `scripts/setup-release-secrets.sh`, run by an owner on their own computer.

## Mobile builds

The PushPlay phone app is built here too, for the same reason: `mobile-beta.yml` makes the Android test build (and sends it to testers when asked), and `mobile-release.yml` sends a signed build to Google Play's internal testing track and to TestFlight. Both use the shared steps in [mobile-ci](https://github.com/Visual-Zone-Development/mobile-ci) and read the private source with the same read-only App. Each store build tags this repo `mobile-v<x.y.z>`.

`mobile-request.json` asks for one without pressing a button: set `kind` to `beta` or `release` and `requested` to the time, and push it on a `claude/**` branch. As committed, its empty `kind` asks for nothing.

The app's signing keys and store keys are entered once with `scripts/setup-mobile-secrets.sh`.
