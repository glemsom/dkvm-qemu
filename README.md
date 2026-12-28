# DKVM QEMU — AMD EPYC/Ryzen Patches

Custom QEMU **11.0.5** build with DKVM patches applied on top of upstream.
The patchset adds AMD die-topology CPUID support, bus-lock detection,
**per-die asymmetric L3 cache** reporting (for Ryzen 9950X3D-style VMs), and
KVM-hypervisor hiding.

> **Full documentation:** See [docs/index.md](docs/index.md).
> **Alpine package repository:** See [README-repo.md](README-repo.md).
> **Contributing:** See [CONTRIBUTING.md](CONTRIBUTING.md).

## Patches we add

All DKVM feature patches live in [`patches/`](patches/) and are applied in
sorted order during the build. The root-level `*.patch` files and
`patches/0006-linux-user-signal...patch` are Alpine/musl compatibility fixes,
not DKVM feature patches.

| Patch | What it changes | User-facing effect |
|-------|-----------------|--------------------|
| [`0001-CPUID.patch`](patches/0001-CPUID.patch) | Implements CPUID leaf `0x80000026` (AMD extended topology) and KVM passthrough | Guest can discover AMD die/module topology |
| [`0002-x-force-cpuid.patch`](patches/0002-x-force-cpuid.patch) | Adds `x-force-cpuid-0x80000026` CPU property + Zen4+ auto-detect | Forces the topology leaf on AMD models; enabled automatically on Zen4+ |
| [`0003-epyc-vcpu.patch`](patches/0003-epyc-vcpu.patch) | Adds **EPYC-Genoa v3** and **EPYC-Turin v2** model versions | Latest models default `x-force-cpuid-0x80000026=on` |
| [`0004-bus-lock-detect.patch`](patches/0004-bus-lock-detect.patch) | Adds `DR6_BLD` handling in KVM | Bus-lock debug exceptions are forwarded correctly |
| [`0005-bus-lock-detect-epyc.patch`](patches/0005-bus-lock-detect-epyc.patch) | Enables `bus-lock-detect=on` on **EPYC-Turin v2** | Latest EPYC-Turin advertises bus-lock detection |
| [`0006-per-die-l3-cache.patch`](patches/0006-per-die-l3-cache.patch) | Adds `l3-cache-size-die<N>` / `l3-cache-assoc-die<N>` properties, storage, validation | Per-die L3 cache configuration (N = 0..7) |
| [`0007-per-die-l3-cpuid-encode.patch`](patches/0007-per-die-l3-cpuid-encode.patch) | Per-die selection in all 3 L3 CPUID encode sites | Each vCPU reports its own die's L3 geometry |
| [`0008-per-die-l3-passthrough.patch`](patches/0008-per-die-l3-passthrough.patch) | Per-die overrides in host passthrough mode | `-cpu host,l3-cache-size-die1=...` works |
| [`0009-hide-kvm-hypervisor.patch`](patches/0009-hide-kvm-hypervisor.patch) | Clears hypervisor CPUID bit, RDRAND bit, and Hyper-V features when `kvm=off` | Hides KVM/Hyper-V detection from the guest |

## Using the patches (QEMU flags)

All DKVM features are configured through standard QEMU `-cpu` properties and
the `-smp` topology. Values for `l3-cache-size-die<N>` are **bytes** (for
example `33554432` = 32 MB); do not use `M`/`G` suffixes.

### Per-die asymmetric L3 cache (model mode)

```sh
# 2 dies: die0 = 32 MB, die1 = 96 MB
qemu-system-x86_64 \
  -cpu EPYC-Turin,l3-cache-size-die0=33554432,l3-cache-size-die1=100663296 \
  -smp 16,dies=2,cores=8,threads=1

# Optional 3D V-Cache associativity override
qemu-system-x86_64 \
  -cpu EPYC-Turin,l3-cache-size-die1=100663296,l3-cache-assoc-die1=12 \
  -smp 16,dies=2,cores=8,threads=1
```

- `EPYC-Turin` (latest version, v2) already enables
  `x-force-cpuid-0x80000026` and `bus-lock-detect`; use
  `EPYC-Turin-v1` if you need the older defaults.
- `-smp dies=N` must match the die indices you configure.
- Dies without a per-die property use the CPU model's default L3.
- `l3-cache=off` together with any per-die property is an error.
- A die index `>=` the `-smp dies` count produces a warning and is ignored.

### Per-die asymmetric L3 cache (host passthrough)

```sh
# Override die1 L3 to 96 MB; die0 uses native host passthrough
qemu-system-x86_64 -cpu host,l3-cache-size-die1=100663296

# Pure passthrough (no per-die properties)
qemu-system-x86_64 -cpu host
```

In passthrough mode, overridden dies use hardcoded Zen 5 L3 geometry
(64-byte lines, 16-way associativity, 1 partition); non-overridden dies use
the host's native cache values.

### AMD die-topology leaf

`x-force-cpuid-0x80000026` is enabled automatically on Zen4+ AMD CPUs
(family `> 0x19`, or family `0x19` with models `0x10-0x1f` / `0x60-0xaf`).
Set it explicitly for older AMD models:

```sh
-cpu EPYC-<model>,x-force-cpuid-0x80000026=on
```

### Bus-lock detection

`EPYC-Turin` v2 enables `bus-lock-detect=on` by default. On other models you
can request it explicitly (patch 0004 provides the required KVM handling):

```sh
-cpu EPYC-<model>,bus-lock-detect=on
```

### Hide KVM / Hyper-V from the guest

Pass `-kvm` (or `kvm=off`) to disable KVM CPUID exposure:

```sh
-cpu host,-kvm
```

Patch 0009 additionally clears the CPUID hypervisor-present bit, the RDRAND
bit, and all Hyper-V feature/CPUID/MSR exposure. **Note:** clearing RDRAND
removes that CPU feature from the guest.

## Quick start (build from source)

```sh
git clone https://github.com/glemsom/dkvm-qemu.git
cd dkvm-qemu
./dev-build.sh
./dev-test.sh build/out/qemu-system-x86_64
```

Or [install via APK](docs/tutorial/install-via-apk.md) on Alpine Linux.

## Limitations

- Per-die overrides cover L3 only, with up to 8 dies (`MAX_DIES`).
- Passthrough overrides assume Zen 5 L3 geometry.
- There is no native libvirt schema; use `<qemu:commandline>` (see the
  [libvirt guide](docs/howto/libvirt-integration.md)).
- Properties are configured at CPU realize time; VM migration uses QEMU's
  standard property mechanism.

## Documentation

- [Documentation index](docs/index.md) — full Diátaxis map
- [Tutorial: Getting Started](docs/tutorial/getting-started.md) — build from source
- [Tutorial: Install via APK](docs/tutorial/install-via-apk.md) — pre-built packages
- [How-to: QEMU Flags](docs/howto/qemu-flags.md) — detailed flag recipes and validation
- [How-to: Simulate 9950X3D](docs/howto/simulate-9950x3d.md) — full example VM
- [How-to: Debug Per-Die L3](docs/howto/debug-per-die-l3.md) — troubleshooting
- [How-to: libvirt Integration](docs/howto/libvirt-integration.md) — libvirt setup
- [How-to: Testing](docs/howto/testing.md) — test suite guide
- [Reference: Patches](docs/reference/patches.md) — patch details
- [Reference: CPU Properties](docs/reference/cpu-properties.md) — property reference
- [Reference: Glossary](docs/reference/glossary.md) — domain terminology
- [Explanation: Architecture](docs/explanation/architecture.md) — per-die L3 design
- [Explanation: AMD Die Topology](docs/explanation/amd-die-topology.md) — AMD chiplet background
- [Explanation: CPUID Cache Encoding](docs/explanation/cpuid-cache-encoding.md) — CPUID leaf details
- [ADR-0001](docs/adr/0001-per-die-asymmetric-l3-cache.md) — architecture decision record
