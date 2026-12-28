# How-to: Build and QEMU Flags

This guide covers building DKVM QEMU and configuring its patched features via
`-cpu` properties and `-smp` topology.

---

## Build

```sh
# Docker dev build (applies all patches, outputs qemu-system-x86_64)
./dev-build.sh

# Or use the Alpine APKBUILD directly:
abuild checksum   # update checksums
abuild -r         # build
```

## QEMU Flags

All DKVM features are configured through standard QEMU CPU properties on the
`-cpu` flag plus the `-smp` topology.

### CPU model versions

The patches add new CPU model versions:

| Model | Latest version | Defaults added by patches |
|-------|----------------|---------------------------|
| `EPYC-Turin` | v2 | `x-force-cpuid-0x80000026=on`, `bus-lock-detect=on` |
| `EPYC-Genoa` | v3 | `x-force-cpuid-0x80000026=on` |

Use the unversioned model name (for example `EPYC-Turin`) to get the latest
version, or select an older version with `EPYC-Turin-v1` / `EPYC-Genoa-v2`.

### Enable die topology (required for per-die L3)

`x-force-cpuid-0x80000026` is enabled automatically on Zen4+ AMD CPUs
(family `> 0x19`, or family `0x19` with models `0x10-0x1f` / `0x60-0xaf`).
Set it explicitly on older AMD models:

```sh
-cpu EPYC-<model>,x-force-cpuid-0x80000026=on
```

Without the topology leaf (`0001`/`0002`), vCPUs cannot map to their dies and
per-die L3 properties are ineffective.

### Per-die asymmetric L3 cache (model mode)

Sizes are in **bytes** (use numeric values, not `M`/`G` suffixes).

```sh
# EPYC-Turin, 2 dies, die0=32MB (33554432), die1=96MB (100663296)
-cpu EPYC-Turin,l3-cache-size-die0=33554432,l3-cache-size-die1=100663296 \
  -smp 16,dies=2,cores=8,threads=1

# With associativity override for 3D V-Cache
-cpu EPYC-Turin,l3-cache-size-die1=100663296,l3-cache-assoc-die1=12 \
  -smp 16,dies=2,cores=8,threads=1
```

`-smp dies=N` must match the die indices you configure. Unspecified dies use
the CPU model's default L3.

### Per-die asymmetric L3 cache (host passthrough mode)

```sh
# Host passthrough, override die1 L3 to 96MB (100663296) (9950X3D simulation)
-cpu host,l3-cache-size-die1=100663296

# Passthrough without per-die props → pure host passthrough, no change
-cpu host
```

In passthrough mode, overridden dies use hardcoded Zen 5 L3 geometry
(64-byte lines, 16-way associativity, 1 partition); non-overridden dies use
native host passthrough.

### Bus-lock detection

`EPYC-Turin` v2 enables `bus-lock-detect=on` by default. Other models can
request it explicitly; patch `0004` supplies the required KVM `DR6_BLD`
handling:

```sh
-cpu EPYC-<model>,bus-lock-detect=on
```

### Hide KVM / Hyper-V from the guest

Pass `-kvm` (equivalent to `kvm=off`) to hide KVM from the guest:

```sh
-cpu host,-kvm
```

Patch `0009` clears the CPUID hypervisor-present bit, the RDRAND bit, and all
Hyper-V feature/CPUID/MSR exposure when `kvm=off` is set. Clearing RDRAND
removes that CPU feature from the guest.

### Validation examples

```sh
# Error: per-die property requires l3-cache=on
-cpu EPYC-Turin,l3-cache=off,l3-cache-size-die0=33554432

# Warning: die index 3 exceeds 2-die topology (ignored)
-cpu EPYC-Turin,l3-cache-size-die3=100663296 -smp 8,dies=2,cores=4
```

## Test

For a full 9950X3D simulation walkthrough, see [Simulate 9950X3D](simulate-9950x3d.md).

See [Testing](testing.md) for the test suite guide.
