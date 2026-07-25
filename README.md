# FoamCut Releases

Public installers and auto-update manifests for **FoamCut**.

- **Source code** lives in a private repository.
- This repository only publishes **signed binaries**, release notes, and updater metadata.
- Download the latest build from [Releases](https://github.com/sclMAX/foamcut-releases/releases).

## Channels

| Channel | Tag pattern | Notes |
|---------|-------------|--------|
| Stable  | `vX.Y.Z` (no suffix) | Production updates (`latest.json`) |
| Pre-release | `vX.Y.Z-beta.N` etc. | Marked as GitHub pre-release; not used by stable updater |

## Security

Update packages are signed with Tauri's updater keypair. The app verifies signatures before install.

Do not open support tickets about source availability here — this repo intentionally contains no application source.
