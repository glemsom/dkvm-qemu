# QEMU Alpine Package Repository

This repository automatically builds custom Alpine Linux packages for QEMU with additional patches and optimizations for x86_64 virtualization.

## Overview

- **Purpose**: Custom QEMU builds with AMD die-topology CPUID, bus-lock detection, per-die asymmetric L3 cache, and KVM-hiding patches
- **Build System**: Automated via GitHub Actions
- **Signing**: Packages are signed with a private key stored in GitHub Secrets

## Repository Structure

```mermaid
graph TD
    Root["."]
    Root --> APKBUILD
    Root --> patches["patches/"]
    patches --> p1["0001-CPUID.patch"]
    patches --> p2["0002-x-force-cpuid.patch"]
    patches --> p3["0003-epyc-vcpu.patch"]
    patches --> p4["0004-bus-lock-detect.patch"]
    patches --> p5["0005-bus-lock-detect-epyc.patch"]
    patches --> p6["0006-per-die-l3-cache.patch"]
    patches --> p7["0007-per-die-l3-cpuid-encode.patch"]
    patches --> p8["0008-per-die-l3-passthrough.patch"]
    patches --> p9["0009-hide-kvm-hypervisor.patch"]
    patches --> p_etc["..."]
    Root --> keys["keys/"]
    keys --> signkey["signkey.rsa.pub"]
    Root --> Dockerfile
    Root --> create_repo["create-repo.sh"]
    Root --> qemu_post["qemu.post-install"]
    Root --> qemu_pre["qemu.pre-install"]
    Root --> qemu_pru["qemu.pre-upgrade"]
    Root --> github[".github/workflows/"]
    github --> build["build.yml"]
```

## Features

### Custom Patches

- **Extended CPU Topology (Fn80000026)**: CPUID support for extended CPU topology enumeration, with `x-force-cpuid-0x80000026` and EPYC-Genoa v3 / EPYC-Turin v2 defaults
- **Bus Lock Detection**: `DR6_BLD` KVM handling and `bus-lock-detect=on` on EPYC-Turin v2
- **Per-Die Asymmetric L3 Cache**: `l3-cache-size-die<N>` / `l3-cache-assoc-die<N>` properties for model and host-passthrough modes
- **KVM Hypervisor Hiding**: `-kvm` / `kvm=off` clears the hypervisor bit, RDRAND bit, and Hyper-V CPUID/MSR exposure
- **Musl/liburing Compatibility**: Fixes for Alpine's musl libc and modern liburing (separate from the DKVM feature patches in `patches/`)

### Build Configuration

The package is built with:
- KVM acceleration enabled
- Seccomp sandboxing
- VirtFS/9p support
- Vhost-net, VDE networking
- TPM support
- Zstd, Snappy, LZO compression

## Adding the Repository

### 1. Import the signing key

Download the public key directly from the repository and install it into Alpine's trusted keys directory:

```bash
wget -O /etc/apk/keys/signkey.rsa.pub https://glemsom.github.io/dkvm-qemu/x86_64/signkey.rsa.pub
```

Alternatively, if you have cloned this repository locally:

```bash
cp keys/signkey.rsa.pub /etc/apk/keys/
```

### 2. Add the repository URL

Add the repository to `/etc/apk/repositories`:

```bash
echo "https://glemsom.github.io/dkvm-qemu/x86_64" >> /etc/apk/repositories
```

### 3. Install packages

Update the package index and install the desired packages:

```bash
apk update
apk add qemu qemu-system-x86_64
```

## CI/CD

This repository uses GitHub Actions to automatically build and publish packages:

- **Triggers**: Push to main branch (when Dockerfile, APKBUILD, or patches change) or manual dispatch
- **Build**: Packages are built in a Docker container with Alpine 3.25.1
- **Sign**: Packages are signed using the private key stored in `SIGNING_PRIVATE_KEY` secret
- **Publish**: The signed repository is published to GitHub Pages

### Required Secrets

- `SIGNING_PRIVATE_KEY`: RSA private key matching `keys/signkey.rsa.pub`

## Files Reference

| File | Description |
|------|-------------|
| `APKBUILD` | Alpine package build recipe |
| `create-repo.sh` | Creates signed APKINDEX.tar.gz |
| `Dockerfile` | Alpine-based build environment |
| `.github/workflows/build.yml` | GitHub Actions CI/CD pipeline |
| `patches/*.patch` | QEMU source patches |
| `keys/signkey.rsa.pub` | Public key for package verification |