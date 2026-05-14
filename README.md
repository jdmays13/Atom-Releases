# Atom Releases

Public auto-update channel for [Atom](https://atom.issyx.com) — the desktop installer + update manifests live here.

Source code is in the private [Atom-Harness](https://github.com/jdmays13/Atom-Harness) repo. This repo holds nothing but release artifacts: the `.exe` installers, their `.blockmap` delta hashes, and the `latest.yml` manifest that electron-updater reads.

## Install

Grab the newest `Atom Setup X.Y.Z.exe` from [Releases](https://github.com/jdmays13/Atom-Releases/releases/latest). Run it. First launch will show Windows SmartScreen — click "More info" → "Run anyway." Reputation builds with each install.

## Auto-update

Once installed, the app checks for new versions ~60s after launch (or via **Click your name → Check for updates**). Updates download in the background; you click Restart to apply.
