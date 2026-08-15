# RPCS3 for Termux

A portable build of **RPCS3** for **Termux (Android ARM64)**.

This repository provides prebuilt portable releases of RPCS3 that can run from your home directory without installing into the Termux prefix.

> **Note**
> This is **not** an official RPCS3 project. It is an unofficial portable build for Termux.

## Features

- Portable installation (`~/rpcs3`)
- Built for Android ARM64 / Termux
- Uses Vulkan renderer
- Bundled runtime libraries for portability
- No installation into `$PREFIX` required

## Requirements

- Termux
- A Vulkan-capable Android device
- Mesa Freedreno Vulkan package (install it from Termux package)

## Installation

1. Download the latest `rpcs3-termux-portable.tar.gz` from the Releases page.
2. Extract it:

```bash
tar -xzf rpcs3-termux-portable.tar.gz -C "$HOME"
```

3. Run:

```bash
~/rpcs3/rpcs3
```

## Credits

This project is built from the **aarch64-port** branch of daviDarthemis's RPCS3 fork.

Special thanks to:

- daviDarthemis for the ARM64/Android port work.
- The RPCS3 developers for creating and maintaining RPCS3. 0

Original repositories:

- https://github.com/daviDarthemis/rpcs3
- https://github.com/RPCS3/rpcs3

## Disclaimer

This repository only distributes builds for Termux.

RPCS3 is licensed under the GNU GPL v2.0. See the original project for licensing information. 1
