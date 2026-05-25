<!--
SPDX-FileCopyrightText: 2026 skunkie

SPDX-License-Identifier: MIT
-->

# Example Rust Package

A Rust application packaged for OpenWrt using nFPM and GitHub Actions.

## Overview

This project demonstrates how to build a Rust application for OpenWrt and create installable packages (IPK and APK formats) that can be deployed on OpenWrt routers and devices.

## Features

- Cross-compilation for multiple architectures using `cross`
- Automatic package building via GitHub Actions on tag pushes
- Release management with GitHub Releases
- Support for multiple OpenWrt subtargets
- Init script integration for OpenWrt's procd

## Supported Architectures

| Architecture | OpenWrt Subtarget  | CFLAGS                                  |
| ------------ | ------------------ | --------------------------------------- |
| x86_64       | x86_64             | `-O2 -pipe`                             |
| aarch64      | aarch64_cortex-a53 | `-O2 -pipe -march=armv8-a+crc`          |
| aarch64      | aarch64_cortex-a72 | `-O2 -pipe -march=armv8-a+crc+crypto`   |
| aarch64      | aarch64_cortex-a76 | `-O2 -pipe -march=armv8.2-a+crc+crypto` |
| aarch64      | aarch64_generic    | `-O2 -pipe`                             |

## Repository Structure

```
.
├── .github/workflows/release.yml    # GitHub Actions workflow
├── Cargo.toml                       # Rust project configuration
├── Cargo.lock                       # Rust dependencies lock file
├── nfpm.yaml                        # nFPM package configuration
├── files/
│   ├── example.conf                 # UCI configuration file
│   └── example.init                 # OpenWrt init script
├── src/
│   └── example.rs                   # Main application source
└── README.md                        # This file
```

## Building Locally

### Prerequisites

- Rust toolchain (recommended: use `rustup`)
- `cross` for cross-compilation
- `nFPM` for packaging

```bash
# Install cross
cargo install cross --git https://github.com/cross-rs/cross

# Install nFPM
go install github.com/goreleaser/nfpm/v2/cmd/nfpm@v2.46.3
```

### Build Process

1. Build for your target architecture:

```bash
# For x86_64
cross build --target x86_64-unknown-linux-musl --release

# For aarch64
cross build --target aarch64-unknown-linux-musl --release
```

2. Copy the binary to the dist directory:

```bash
mkdir -p dist/bin
cp target/x86_64-unknown-linux-musl/release/example dist/bin/example
# or for aarch64:
# cp target/aarch64-unknown-linux-musl/release/example dist/bin/example
```

3. Build the package:

```bash
# Set environment variables
export ARCH=x86_64  # or aarch64_cortex-a53, etc.
export VERSION=1.0.0

# Build IPK package
nfpm pkg --config nfpm.yaml --packager ipk --target dist/example_${ARCH}.ipk

# Build APK package (for OpenWrt with APK)
nfpm pkg --config nfpm.yaml --packager apk --target dist/example_${ARCH}.apk
```

## Deployment

### Using opkg (OpenWrt Package Manager)

```bash
# Transfer the IPK file to your OpenWrt device
scp dist/example_x86_64.ipk root@192.168.1.1:/tmp/

# SSH to your device and install
ssh root@192.168.1.1
opkg install /tmp/example_x86_64.ipk
```

### Using apk (Alpine Package Keeper)

```bash
# Transfer the APK file to your OpenWrt device
scp dist/example_x86_64.apk root@192.168.1.1:/tmp/

# SSH to your device and install
ssh root@192.168.1.1
apk add /tmp/example_x86_64.apk
```

## Configuration

After installation, configure the service using UCI:

```bash
# View current configuration
uci show example

# Modify configuration (e.g., change port)
uci set example.@global[0].port='8081'
uci commit example

# Restart service
service example restart
```

Configuration file location: `/etc/config/example`

## Releasing

Releases are automatically created when you push a Git tag:

```bash
# Create and push a tag
git tag v1.0.0
git push origin v1.0.0
```

This triggers the GitHub Actions workflow which:
1. Builds the application for all supported architectures
2. Creates both IPK and APK packages
3. Uploads artifacts to a GitHub Release

## Customization

### Modifying the nFPM Configuration

Edit `nfpm.yaml` to customize:
- Package metadata (name, version, description)
- File contents and permissions
- Package dependencies
- Package type (ipk, apk, deb, rpm)

### Adding More Architectures

Add new matrix entries in `.github/workflows/release.yml`:

```yaml
- target: riscv64gc-unknown-linux-musl
  arch: riscv64
  cflags: "-O2 -pipe -march=rv64gc"
```

### Modifying the Init Script

Edit `files/example.init` to customize:
- Service start/stop behavior
- Environment variables
- User context
- Respawn settings

## License

MIT
