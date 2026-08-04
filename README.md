# orbit-windows-binaries

📦 Packages repository containing the latest stable signed Windows builds for [Orbit Browser](https://safecircle.tech/orbit) by [SafeCircle](https://safecircle.tech).

This repository is used as part of the release pipeline. During a stable release, the CI workflow clones this repo to retrieve signed Windows binaries (installer + MAR update files) that have been processed through code signing.

Forked from [zen-browser/windows-binaries](https://github.com/zen-browser/windows-binaries).

## Structure

```
windows-x64-signed-x86_64/
  orbit-browser.win-x86_64.zip   # Signed x64 build archive
  orbit.installer.exe             # Signed x64 NSIS installer
  windows.mar                     # x64 update package (MAR)
  update_manifest/                # Update XML manifests for x64

windows-x64-signed-arm64/
  orbit-browser.win-arm64.zip     # Signed ARM64 build archive
  orbit.installer-arm64.exe       # Signed ARM64 NSIS installer
  windows-arm64.mar               # ARM64 update package (MAR)
  update_manifest/                # Update XML manifests for ARM64
```

## Usage

This repo is cloned automatically during stable release builds:

```yaml
- name: Download object files
  run: git clone https://github.com/safecircleia/orbit-windows-binaries.git .github/workflows/object --depth 1
```

The signed artifacts are then included in the GitHub release and update manifests.
