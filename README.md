# OrionOS releases

This repository hosts public release files for the Arch-based OrionOS workstation.

Get reviewed builds from [Releases](https://github.com/OrionAISystems/OrionOS/releases). Release notes describe what's included, the supported Arch snapshot, and any manual update steps.

Update Orion reads the latest stable release from this repository. Each release includes a signed `release.txt` manifest, its `release.txt.sig` signature, and an immutable `orion-<sequence>.tar` bundle. OrionOS verifies the manifest with its installed public key and checks the bundle digest before using the files. The Arch base system uses the [Arch Linux Archive](https://archive.archlinux.org/).

The channel opens when the first signed stable release is published.
