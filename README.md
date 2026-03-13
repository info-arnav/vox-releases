# Vox Releases

Public release artifacts and auto-update metadata for Vox.

## Vox

Vox is a desktop AI operator that can research, write, read local files, send email, and run multi-step tasks from voice or text.

- Website: https://www.vox-ai.chat
- Support: info@vox-ai.chat
- Release repo: https://github.com/info-arnav/vox-releases

## What This Repo Contains

This repository is intentionally public and release-only.

- Signed desktop installers
- Auto-update metadata files
- Versioned release tags such as `v5.0.5`
- Release notes for each shipped build

The source code for Vox is maintained separately.

## Current Platform Status

| Platform | Status | Notes |
| --- | --- | --- |
| macOS | Active | Public release artifacts and auto-update metadata are published here |
| Windows | Paused | Release publishing is currently disabled |
| Linux | Paused | Release publishing is currently disabled |

## Release Assets

Each release may include some or all of the following files:

- `vox-x.y.z.dmg`
  Manual installer for macOS.
- `Vox-x.y.z-arm64-mac.zip`
  Used by Electron auto-update on macOS.
- `latest-mac.yml`
  Update manifest used by installed Vox clients to discover the newest macOS build.
- `*.blockmap`
  Differential update metadata used to reduce download size during updates.

## Tags And Versions

- Release tags use the format `vMAJOR.MINOR.PATCH`
- Example: `v5.0.5`
- The GitHub release tag, app version, and published update metadata are kept aligned

## Install And Update

For manual installation:

1. Open the latest release on this repository.
2. Download the `.dmg` file.
3. Install Vox on macOS.

For automatic updates:

- Vox checks this repository for the latest macOS release metadata
- Installed clients use `latest-mac.yml` and the matching zip artifact
- Update-ready builds can then be installed from inside the app

## Notes

- Release publishing currently targets macOS only
- Older failed or internal test tags may exist in the source repository, but this repository is the public source of truth for downloadable builds
- If you need help installing or updating Vox, email `info@vox-ai.chat`
