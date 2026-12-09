# Saleem (سليم) — Android downloads

Public download home for **Saleem**, an offline-first interactive learning app for young children (Arabic and English).

The app source code is private. This repository only hosts the APK builds, so the download button on my portfolio works without a GitHub account.

- **Portfolio page:** https://personal-portfolio-vxfk.onrender.com/ar/selim-app
- **Latest release:** https://github.com/mkarem4/selim-app-downloads/releases/tag/v0.1.0

## Install

1. Download the APK from the release.
2. Open it on the phone and allow installs from this source when Android asks.
3. If an older QA build (qa.3 or earlier) is still installed, uninstall it first: it was signed with a different key, so Android will refuse the install over it.

## Update check

`version.json` in the root of this repository is the file the app reads on launch. It must always point at the current release.
