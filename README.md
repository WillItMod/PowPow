# PowPow (public)

This repo contains the **public release-facing home** for `PowPow`.

It is intended to be the public anchor point for:
- GHCR package linkage
- release notes
- future app recipe files
- public documentation

It must **not** contain the private working application source code.

The private build repo publishes the application image and holds the active implementation work.

## Current status

- `PowPow` is the LTC/DOGE merged-mining app.
- Current dev-store package version: `0.2.12-dev`
- Current dev-store package: `WillItMod/umbrel-dev-community-store/willitmod-dev-powpow`
- The private build repo is `WillItMod/PowPow_Build`.
- The build repo publishes the app image to `ghcr.io/willitmod/powpow-app`.
- Public packaging and store recipe files can be added here as the app moves toward release.
- Miner endpoint for the current dev-store build: `stratum+tcp://<host-ip>:9555`
- For the cross-project version matrix and release/changelog pointers, see `https://github.com/WillItMod/AxeSuite/blob/main/docs/releases.md`.
